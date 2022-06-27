# Para-Generator
The para generator is a code generation pattern, a creation pattern, with an optional micro-service pattern.
It generates a class, with attributes and methods based on comments and a plantUML or abstract definition of the class.
Given an Abstract Class A
<p>
@startuml
Abstract Class A
+attribute001
+attribute00m
+method001
+method00n
@enduml
</p>


we define a composition to generate a class B that implements A, with a code generation class CG, which returns an implementation of A.
<p>
@startuml
Class CG
+attribute class A
+method callAPI(A): B
@enduml
</p>
callAPI, is a micro-service architecture using a codegenerator like the CodeGen API or Codex API.

