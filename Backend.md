# Avoiding circular dependencies with nestJS and linkTable

We have implement linkTable with one to many relation with over entities, this allow us to define rights for the entity A on entity B
But this introduce circular dependencie problem. I manage to find a workaround using forwardRef() functions from nest( see : https://docs.nestjs.com/fundamentals/circular-dependency) 
But this allow us to import module A and B into the link module but not the linkModule into module A or B. 
Module A and Module B take care of there own logic and Link Module handle the logic that concern A AND B modules.

## Historic 
We used to avoid this problem by creating a C module.
This module imported module A & B & Link but this have for side effect to increese code base a lot, we decided to change this into this branch : https://github.com/SCENE-CE/mirador-multi-user/tree/backend-clear-useless-routes