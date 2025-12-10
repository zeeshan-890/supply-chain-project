# Complete Multi-Distributor Order Management System

## Overview
This system implements a complete multi-hop distribution chain where orders can flow through multiple distributors before reaching the customer.

## Order Flow

### 1. Initial Order Creation
**Customer → Supplier**
- Customer browses products and places order (PENDING status)
- Order appears in Supplier's "Manage Orders" page

### 2. Supplier Approval
**Supplier Actions** (`/supplier/orders/manage`)
- **PENDING Orders**: Can approve or reject
  - **Approve**: Select distributor & transporter, sign with private key → Creates Leg 1 (Supplier → Distributor)
  - **Reject**: Provide reason → Order CANCELLED
  
- **PENDING_REASSIGN Orders**: Can reassign to new distributor
  - Occurs when distributor rejects
  - Select new distributor & transporter → Creates new Leg 1

### 3. Distributor Leg 1 (First Distributor)
**Distributor Actions** (`/distributor/orders/assigned`)
- **PENDING leg**: Accept or Reject
  - **Accept**: Leg status → ACCEPTED, waits for shipment
  - **Reject**: Provide reason → Order becomes PENDING_REASSIGN (back to supplier)
  
- **IN_TRANSIT leg**: Confirm Receipt when goods arrive
  - **Confirm Receipt**: Leg status → DELIVERED, order moves to "Held Orders"

### 4. Distributor Held Orders
**Distributor Actions** (`/distributor/held-orders`)
- Orders with DELIVERED legs that distributor physically possesses
- Can **Forward** order to:
  - **Customer**: Direct delivery (ends chain)
  - **Another Distributor**: Creates new leg (Distributor1 → Distributor2)

### 5. Distributor Leg 2+ (Additional Distributors)
**Subsequent Distributors** - Same process as Leg 1:
1. Receive assignment → Accept/Reject
2. Goods shipped → IN_TRANSIT
3. Confirm receipt → DELIVERED → Held Orders
4. Forward to Customer or another Distributor

### 6. Final Delivery
**Customer Delivery**
- Last distributor forwards directly to customer
- Customer confirms receipt
- Order status → DELIVERED

## Status Transitions

### Order Statuses
```
PENDING → APPROVED → IN_PROGRESS → DELIVERED
    ↓                      ↓
REJECTED              CANCELLED

APPROVED → PENDING_REASSIGN → APPROVED (after reassignment)
```

### Leg Statuses
```
PENDING → ACCEPTED → IN_TRANSIT → DELIVERED
    ↓
REJECTED → (causes PENDING_REASSIGN at order level)
```

## Page Structure

### Supplier Pages
1. **Manage Orders** (`/supplier/orders/manage`)
   - View all orders (PENDING, PENDING_REASSIGN, APPROVED, etc.)
   - Approve PENDING orders → Select distributor & transporter
   - Reassign PENDING_REASSIGN orders → Select new distributor
   - Reject orders with reason

### Distributor Pages
1. **Assigned Orders** (`/distributor/orders/assigned`)
   - **Pending Acceptance**: Accept or reject incoming deliveries
   - **In Transit**: Confirm receipt when goods arrive
   - **Accepted**: Orders waiting for shipment to start

2. **Held Orders** (`/distributor/held-orders`)
   - Orders physically at distributor warehouse
   - Forward to Customer (direct delivery)
   - Forward to Distributor (multi-hop)

### Customer Pages
1. **My Orders** (`/customer/orders`)
   - View order status and tracking
   - Cancel PENDING orders
   - Confirm delivery when received

## Backend Endpoints

### Order Management
- `POST /order/:id/approve` - Supplier approves, creates leg
- `POST /order/:id/reject` - Supplier rejects order
- `POST /order/:id/reassign` - Supplier reassigns to new distributor

### Leg Management
- `POST /distributor/legs/:id/accept` - Distributor accepts delivery
- `POST /distributor/legs/:id/reject` - Distributor rejects (→ PENDING_REASSIGN)
- `POST /distributor/legs/:id/confirm-receipt` - Mark received
- `POST /distributor/orders/:id/forward` - Forward to next destination

### Queries
- `GET /supplier/orders` - All supplier orders
- `GET /distributor/orders/assigned` - Legs assigned to distributor
- `GET /distributor/orders/held` - Delivered legs (in warehouse)

## Key Features

### Digital Signatures
- Orders signed with supplier's private key
- Server counter-signature
- QR token generation for verification

### Multi-Hop Support
- Unlimited distributor chain: Supplier → D1 → D2 → D3 → Customer
- Each leg tracked independently
- Leg numbers track sequence (legNumber: 1, 2, 3...)

### Status Tracking
- Real-time status updates
- Visual badges for quick identification
- Grouped display by status

### Error Handling
- Validation prevents self-forwarding
- Ensures previous leg delivered before forwarding
- Ownership validation on all actions

## Example Multi-Hop Flow

```
Customer places order for Product X
    ↓
Supplier approves → assigns Distributor A
    ↓
Distributor A accepts → receives goods → Held Orders
    ↓
Distributor A forwards to Distributor B (different region)
    ↓
Distributor B accepts → receives goods → Held Orders
    ↓
Distributor B forwards to Distributor C (local hub)
    ↓
Distributor C accepts → receives goods → Held Orders
    ↓
Distributor C forwards to Customer
    ↓
Customer receives and confirms → DELIVERED
```

## Implementation Notes

### Service Methods
- `supplierService.getOrders()` - All supplier orders
- `supplierService.getDistributors()` - Available distributors
- `supplierService.getTransporters()` - Available transporters
- `orderService.approveOrder(id, data)` - Approve with distributor selection
- `orderService.reassignOrder(id, data)` - Reassign to new distributor
- `distributorService.acceptLeg(legId)` - Accept delivery assignment
- `distributorService.rejectLeg(legId, {reason})` - Reject with reason
- `distributorService.confirmReceipt(legId)` - Confirm received goods
- `distributorService.forwardOrder(orderId, data)` - Forward to next destination

### Data Models
- **Order**: Main order record with overall status
- **OrderLeg**: Individual hop in distribution chain
  - `fromType`: SUPPLIER | DISTRIBUTOR
  - `toType`: DISTRIBUTOR | CUSTOMER
  - `fromSupplierId` / `fromDistributorId`
  - `toDistributorId` (null if toType = CUSTOMER)
  - `legNumber`: Sequence number (1, 2, 3...)
  - `status`: PENDING, ACCEPTED, IN_TRANSIT, DELIVERED, REJECTED

### UI Components
- Dialog components for approve/reject/reassign/forward
- Dropdown selectors for distributors and transporters
- Status badges with color coding
- Statistics cards showing counts
- Grouped tables by status (pending, in-transit, accepted)
