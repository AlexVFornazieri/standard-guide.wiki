## `no-return-assign` behavior changed with arrow functions

Um erro que enfrentei  ao aplicar o standard em projetos React, foi o "Arrow function should not return assignment", o mesmo que é resolvido com a adição de parenteses, embora ainda continue retornando uma atribuição. A solução para contornar o erro foi apresentada [nesssa resposta](https://github.com/eslint/eslint/issues/5150#issuecomment-181875060).

`// Arrow function should not return assignment`
`// Arrow function não deve retornar atribuições`
`const a = (v) => v.b = 1`
`// passes`
`// cógido ok`
`const a = (v) => (v.b = 1)`
