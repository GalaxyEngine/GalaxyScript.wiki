### With xmake and visual studio

(specify visual studio version)
```bash
xmake f -p windows --vs=20** -a x64 -P example/ExampleProject
xmake project -k vsxmake -P example/ExampleProject
```
then run the example/ExampleProject/vsxmake**/example.sln, build it like a normal visual studio project

```bash
xmake f -p windows --vs=20** -a x64 -P example
xmake project -k vsxmake -P example
```

then run the example/vsxmake**/example.sln, build it like a normal visual studio project, and then run it