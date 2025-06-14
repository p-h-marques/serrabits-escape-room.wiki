# Hello world!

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

E com isso, já foi possível rascunhar algumas telas