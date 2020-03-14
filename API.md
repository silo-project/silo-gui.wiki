Back-end interface and Circuit compile is divided with Editor.

Editor calls Circuit compile when they start Simulator.

Circuit Compiler takes NAME Main Circuit and Library Manager(with Part Manager)

CLASS Library Manager contains:
- MAP<Library ID, CLASS Library> // Library ID 0, 1, ...
- Function LibraryLoader(NAME Library, ID) // Root File Library Has Library ID 0xFFFFFFFF(UINT32 -1)

CLASS Library contains:
- MAP<Part ID, CLASS Part> // 0, 1, ... have nothing to do with Library ID
- Function Find Part By Name
- Function Part ADD/DELETE
- Function Part Copy

CLASS Part contains: // Just Template, Not For Simulate
- Library ID, Part ID
- Function DrawCircuit(POINTER CLASS CircuitPart)
- Function GenerateCircuitPart(MAP OPTIONS)
- MAP<IO Pin ID, Position> // OFFSET

For Real Circuit:

CLASS CircuitPart contains:
- Position
- MAP<Option Name, Value>
- MAP<IO Pin ID, CLASS Pin>
- POINTER CLASS Part

CLASS Pin contains:
- ENUM Type
- Width
- POINTER CLASS Wire

CLASS Wire contains:
- CLASS Value

Function WireManager:
    Loop All Part and Take Pin/Wire Start/End position
    Connect Them
    Generate new CLASS Wire if there is new N.C. pin
    MAP'EM ALL!!!

CLASS Value: See Backend Wiki

ENUM Type: Input and Output