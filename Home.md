# Para-Generator
The para generator is a code generation pattern, a creation pattern, with an optional micro-service pattern.
It generates a class, with attributes and methods based on comments and a plantUML or abstract definition of the class.
Given an Abstract Class A
<p>
@startuml<br>
Abstract Class A<br>
+attribute001<br>
+attribute00m<br>
+method001<br>
+method00n<br>
@enduml<br>
</p>


we define a composition to generate a class B that implements A, with a code generation class CG, which returns an implementation of A.
<p>
@startuml<br>
Class CG<br>
+attribute class A<br>
+method callAPI(A): B<br>
@enduml<br>
</p>
callAPI, is a micro-service architecture using a codegenerator like the CodeGen API or Codex API.

