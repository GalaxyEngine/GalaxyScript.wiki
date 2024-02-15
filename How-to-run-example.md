### With xmake and visual studio
```bash
xmake f -p windows --vs=20** -a x64 -P example
xmake project -k vsxmake
```
(specify visual studio version)

and then run the vsxmake**/example.sln
and build it like a normal project