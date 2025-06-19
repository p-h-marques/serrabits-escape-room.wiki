Aqui eu vou explicar um pouco o passo a passo da elaboração da solução, desde o planejamento até a entrega final!

### #1: Diagrama de sequência

Para entender o que eu precisaria levantar de front, back e banco de dados, eu elaborei um diagrama de sequência partindo do enunciado proposto e das ações do usuário, e a partir disso listando quais passos a minha aplicação deveria ser capaz de dar, para conduzir o usuário durante o jogo.

O armazenamento do usuário, seu progresso e a validação das respostas foram etapas atribuídas ao BE conforme especificação.

![image](https://github.com/user-attachments/assets/aa5604c2-05ef-40b6-84b1-8ffd782693df)

> O diagrama estará no repositório em **docs/diagram.uml**

### #2: Protótipo

Com o diagrama de sequência concluído, consegui identificar alguns potenciais entregáveis de design:

- Tela de boas-vindas
- Telas com os desafios (1, 2 e 3)
- Tela de sucesso ao final
- Modal de sucesso na etapa
- Modal de erro na etapa

E com isso, já foi possível rascunhar algumas telas:

![image](https://github.com/user-attachments/assets/da37f40d-216f-44d7-ba15-9579e8b5bdbe)

Caso queira visualizar o protótipo feito, ele está disponível [aqui!](https://www.figma.com/design/32gogFpxlI3vB9YOKb05Sf/serrabits-escape-room?node-id=0-1&t=5cDYBqNyDWBZ3bnz-1)

### #3: Desenvolvimento

Com todos os recursos de Backend e Frontend já levantados, agora é a hora do desenvolvimento! Nessa etapa, tomei algumas decisões para direcionar meu processo:

- Ao invés de fazer todos os recursos de backend primeiro, ou todos os componentes & modais, decidi seguir o diagrama de sequência, estruturando os recursos na ordem a qual o usuário percorrerá a aplicação;
- Com a maioria das entidades da aplicação já identificadas, vou rascunhar previamente a estrutura da aplicação, para que eu possa alocar os recursos de forma organizada;

### #4: Estrutura da aplicação

```
src/
├── assets/
│   └── fibonacci.png
├── components/
│   ├── Header/
│   ├── DefaultText/
│   ├── BigText/
│   ├── Button/
│   ├── NumberButton/
│   └── SecondaryButton/
├── entities/
├── migrations/
├── types/
│   ├── user/
│   ├── EnumStep/
│   └── answer/
├── guards/
│   └── withCorrectStep/
├── hooks/
│   └── useStoredUser/
├── modals/
│   ├── LoaderModal/
│   ├── SuccessModal/
│   └── ErrorModal/
├── pages/
│   ├── api/
│   │   ├── get/
│   │   │   └── register user by id/
│   │   └── validate answer/
│   ├── Welcome/
│   ├── Fibonacci/
│   ├── Keys/
│   ├── TicTacToe/
│   └── TheEnd/
```

