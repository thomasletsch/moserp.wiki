### Environment
Mainly administrative domains like value lists or users.
These are the main areas which are covered by Mos Erp currently:

### Facility
Facilities as used for e.g. inventories.

### Product
A product management application. A product can have multiple attributes, consisting of a plain value or of a enumeration from which to choose.
A concrete product is called a ProductInstance, it has concrete values for its attributes.

### Inventory
A facility can act as a warehouse for ProductInstances. An InventoryItem has mainly a location (Facility), a ProductInstance and a quantity. You can book incoming items through IncomingDelivery and outgoing items through OutgoingDelivery. Between Inventories a InventoryTransfer can be made.

*Dependencies:*
  - Facility
  - Product