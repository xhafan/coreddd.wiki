Let's see how to model simplified cargo insurance policy management system using CoreDdd. The insured cargo will be carried on ships and trucks, and there can be many ships and trucks insured within one policy. There will be following aggregate root domain entities (=aggregate roots):
* [Policy](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/Policy.cs) - represents an insurance policy. One policy can have many [policy items](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/PolicyItem.cs), where a policy item can represent a [ship](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/Ship.cs) ([ShipCargoPolicyItem](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/ShipCargoPolicyItem.cs)) or a [truck](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/Truck.cs) ([TruckCargoPolicyItem](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/TruckCargoPolicyItem.cs))
* [PolicyHolder](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/PolicyHolder.cs) - represents a policy holder
* [Ship](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/Ship.cs) - represents a ship
* [Truck](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/Truck.cs) - represents a truck

There will be following non-aggregate root domain entities (=entities):
* [PolicyItem](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/PolicyItem.cs) - represents an insured item on the policy
* [CargoPolicyItem](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/CargoPolicyItem.cs) - represents a policy item related to cargo insurance.
* [ShipCargoPolicyItem](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/ShipCargoPolicyItem.cs) - represents an insured cargo carried on a particular ship
* [TruckCargoPolicyItem](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Domain/TruckCargoPolicyItem.cs) - represents an insured cargo carried on a particular truck

The policy will have a collection of policy items. `CargoPolicyItem` will be derived from `PolicyItem`, and `ShipCargoPolicyItem` and `TruckCargoPolicyItem` will be derived from `CargoPolicyItem`. This model will allow `Policy` to support not just a cargo insurance business, but other types of insurance businesses as well, for instance a car or a van insurance support could be added by deriving `VehiclePolicyItem` from `PolicyItem`, and deriving `CarPolicyItem` and `VanPolicyItem` from `VehiclePolicyItem`.

There will be several commands to manage the system:
* [CreateNewShipCommand](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/Command/CreateNewShipCommand.cs) - creates a new ship
* CreateNewTruckCommand - creates a new truck
* [CreateNewPolicyHolderCommand](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/ComplexDdd/CreateNewPolicyHolderCommand.cs) - creates a new policy holder
* [CreateNewPolicyCommand](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/ComplexDdd/CreateNewPolicyCommand.cs) - creates a new policy
* [AddShipToPolicyCommand](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/ComplexDdd/AddShipToPolicyCommand.cs) - adds a ship to a policy
* AddTruckToPolicyCommand - adds a truck to a policy
