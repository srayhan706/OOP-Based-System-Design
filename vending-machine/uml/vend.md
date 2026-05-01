```mermaid

classDiagram

class VendingMachine {
  -Inventory inventory
  -PaymentService paymentService
  -State currentState
  +selectProduct()
  +insertMoney()
  +dispense()
  +cancel()
  +setState()
}

class Inventory {
  -Map slots
  +isAvailable()
  +getProduct()
  +reduceStock()
}

class ItemSlot {
  -Product product
  -int quantity
  +isEmpty()
  +dispense()
}

class Product {
  -String id
  -String name
  -double price
}

class PaymentService {
  -double balance
  +insertMoney()
  +hasSufficient()
  +deduct()
  +refund()
}

class State {
  <<interface>>
  +selectProduct()
  +insertMoney()
  +dispense()
  +cancel()
}

class IdleState
class HasSelectionState {
  -productId
}
class DispenseState {
  -productId
}

VendingMachine --> Inventory
Inventory --> ItemSlot
ItemSlot --> Product
VendingMachine --> PaymentService
VendingMachine --> State
State <|-- IdleState
State <|-- HasSelectionState
State <|-- DispenseState


```