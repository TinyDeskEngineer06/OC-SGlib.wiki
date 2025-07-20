# Gate Library Documentation
The gate library simplifies control of Stargates, primarily computer dialing. The package path for the gate library is `sglib/gate`.
## Functions
* `gate.getFree(type:string):table`

Returns the component proxy of the first idle gate of the selected type, or nil if all gates of that type are busy.

Gate type string matches strings returned by `getGateType` Stargate method. (i.e. `"MILKYWAY"`, `"PEGASUS"`, `"UNIVERSE"`)

* `gate.dialAddress(proxy:string or table, address:string... or table)`

Begins dialing the specified address with the specified gate, if it is not busy.

Gate to dial with can be specified using either a component proxy (Such as those provided by `component.proxy`) or using a gate type string, in which case the gate used to dial will be the first free one according to `gate.getFree`.

This function is non-blocking and allows for multiple gates to dial in parallel.

* `gate.setIrisClosed(proxy:table, closed:boolean)`

Changes the iris state using a boolean. This function only accepts a gate component proxy, unlike `gate.dialAddress`.