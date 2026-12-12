#### Jumper Guard

Conta digital simulada que protege os clientes contra golpes no Pix.

Projeto final do programa **ElasTech**, desenvolvido pela equipe **JMPR-Tech**.

#### O problema

Golpes no Pix acontecem em segundos: um falso parente com número novo pede dinheiro com urgência, uma falsa central de atendimento pressiona por uma transferência. Quando a vítima percebe, o dinheiro já saiu da conta.

#### A solução

O Jumper Guard analisa cada Pix **antes** de o dinheiro sair:

- **Análise de risco com Machine Learning:** um modelo treinado pela equipe classifica cada transferência como risco baixo ou alto.
- **Pausa Preventiva:** quando o risco é alto, o Pix fica parado para verificação. O dinheiro continua na conta, e o cliente revisa com calma se aprova ou cancela.
- **Horário de proteção:** o cliente escolhe dias e horários em que quer um aviso extra a cada Pix, por exemplo à noite.
- **Assistente virtual com IA:** tira dúvidas sobre Pix e golpes em linguagem simples. Ele orienta, mas **nunca executa operações**.

Quem decide é sempre o backend e o cliente. O modelo de ML e o assistente só informam (RN16).

#### Fluxo de um Pix

```mermaid
flowchart TD
    A[Cliente solicita o Pix] --> B[Backend valida as regras<br/>saldo, destinatário, valor]
    B --> C[API de ML analisa o risco]
    C -->|risco baixo| D[AGUARDANDO_CONFIRMACAO]
    C -->|risco alto| E[AGUARDANDO_VERIFICACAO<br/>Pausa Preventiva]
    E -->|cliente aprova| D
    E -->|cliente cancela| F[CANCELADA]
    D -->|cliente confirma| G[CONCLUIDA<br/>débito e crédito juntos]
    D -->|cliente cancela| F
```

O saldo só muda quando o Pix é confirmado. Débito e crédito acontecem na mesma transação: se uma parte falhar, nada é gravado (RN12).

#### Arquitetura

```mermaid
flowchart LR
    U[Cliente] --> FE[Frontend<br/>Next.js]
    FE --> BE[Backend<br/>Java + Spring Boot]
    BE --> DB[(PostgreSQL)]
    BE --> ML[API de ML<br/>Python + FastAPI]
    BE --> AI[Groq<br/>via Spring AI]
```

| Repositório | O que é | Tecnologias |
|---|---|---|
| [jmpr-backend](https://github.com/JMPR-Tech/jmpr-backend) | API principal: clientes, login, contas, depósitos, Pix com análise de risco, extrato e assistente | Java 21, Spring Boot 4, Spring Data JPA, PostgreSQL, Spring AI (Groq), Swagger |
| [jmpr-ml](https://github.com/JMPR-Tech/jmpr-ml) | API que carrega o modelo treinado e classifica o risco de cada Pix | Python, FastAPI, scikit-learn, pandas |
| [jmpr-frontend](https://github.com/JMPR-Tech/jmpr-frontend) | Telas do cliente: cadastro, login, painel, conta e depósito, Pix, extrato, central de segurança, assistente e configurações | Next.js, React, TypeScript, Tailwind CSS |
| jmpr-docs (este) | Visão geral do projeto e documentação | — |

#### Em produção

| Serviço | Endereço |
|---|---|
| Frontend | https://jmpr-frontend.vercel.app |
| Backend (Swagger) | https://jumperguard-backend.onrender.com/swagger-ui/index.html |
| Backend (health) | https://jumperguard-backend.onrender.com/actuator/health |
| API de ML (Swagger) | https://jumperguard-ml.onrender.com/docs |

Backend e API de ML ficam no Render, o banco no Neon e o frontend na Vercel. No plano gratuito do Render, o primeiro acesso depois de um tempo sem uso pode levar de 1 a 2 minutos; o front mostra um aviso enquanto a conexão é estabelecida. Quando o backend dorme ou reinicia, quem estava logado precisa entrar de novo.

A branch `develop` fica publicada em **homologação**, para testar antes de ir para a `main`: backend em https://jumperguard-backend-hml.onrender.com (Swagger em `/swagger-ui/index.html`, health em `/actuator/health`).

#### Como rodar localmente

Cada repositório tem o passo a passo completo no próprio README. A ordem para subir tudo junto:

1. **Banco e backend** ([README do backend](https://github.com/JMPR-Tech/jmpr-backend#readme)): suba o PostgreSQL no Docker e rode `./mvnw spring-boot:run`. A API fica em http://localhost:8080.
2. **API de ML** ([README do ML](https://github.com/JMPR-Tech/jmpr-ml#readme)): crie o ambiente virtual, instale com `pip install -r requirements.txt` e rode `uvicorn app.main:app --reload`. A API fica em http://localhost:8000.
3. **Ligar o backend ao ML:** por padrão o backend usa o modelo real, chamando a API de ML publicada no Render. Para usar a API de ML da sua máquina, suba o backend com `ML_API_URL=http://localhost:8000`. Para rodar sem a API de ML, use `ML_CLASSIFICADOR=mock` (classificador simulado).
4. **Assistente (opcional):** defina `GROQ_API_KEY` antes de subir o backend. Sem a chave, o resto funciona e o chat responde 502.
5. **Frontend** ([README do front](https://github.com/JMPR-Tech/jmpr-frontend#readme)): crie o `.env.local` com `NEXT_PUBLIC_API_URL=http://localhost:8080`, depois rode `npm install` e `npm run dev`. As telas ficam em http://localhost:3000.

#### Regras de negócio

| Regra | Descrição |
|---|---|
| RN01 | CPF único por cliente |
| RN02 | E-mail único por cliente |
| RN03 | Uma conta digital por cliente, criada no cadastro |
| RN04 | O saldo nunca fica negativo |
| RN05 | Depósito só com valor maior que zero |
| RN06 | Depósito sempre em uma conta existente |
| RN07 | Pix só para destinatário cadastrado (chave CPF, e-mail ou celular) |
| RN08 | Não é permitido Pix para a própria conta |
| RN09 | A conta de origem precisa ter saldo suficiente |
| RN10 | Nenhum Pix mexe no saldo antes da confirmação; o risco define se ele aguarda confirmação ou verificação |
| RN11 | Um Pix concluído não pode ser confirmado de novo |
| RN12 | Débito, crédito e registro acontecem juntos, ou nada acontece |
| RN13 | Toda operação concluída gera registro no extrato |
| RN14 | O cliente consulta só o próprio extrato, com filtros, do mais recente ao mais antigo |
| RN15 | Todo Pix passa pela análise de risco do modelo de ML |
| RN16 | ML e assistente não executam nem autorizam operações; quem decide é o backend |
| RN17 | A idade do cliente não é usada sozinha como critério de risco |
| RN18 | Cadastro do cliente e criação da conta acontecem juntos, ou nada acontece |
| RN19 | Só contas ativas movimentam saldo |
| RN20 | Valor do Pix com até 2 casas decimais; descrição com até 255 caracteres |
| RN21 | A chave Pix do destinatário é guardada e mostrada mascarada |
| RN22 | Pix fora do horário de proteção recebe aviso, mas não é bloqueado só pelo horário (o intervalo pode passar da meia-noite) |
| RN23 | Risco alto sempre exige verificação; falha na análise nunca vira risco baixo |

#### Próximos passos

- Backend usar o cliente da sessão em todas as rotas e recusar o acesso a dados de outro cliente; depois, trocar a sessão em memória por JWT.
- Rota que liste os Pix da conta, para o histórico de segurança e o "Aguardando verificação" completos.
- Gravar as datas no horário de Brasília (`TZ=America/Sao_Paulo` no Render).
- Recuperação de senha.
- Migrações de banco com Flyway e testes automáticos a cada PR (CI).

#### Documentação

- Documento do projeto (ABNT): _link a preencher_
- Slides da apresentação: _link a preencher_
- Vídeo do sistema rodando: _link a preencher_

#### Equipe

Equipe **JMPR-Tech**: [@KamzMello](https://github.com/KamzMello), [@Maria-Eduarda-silva18](https://github.com/Maria-Eduarda-silva18), [@mdouracyfreire](https://github.com/mdouracyfreire), [@Milly56](https://github.com/Milly56), [@pamelaprpn](https://github.com/pamelaprpn) e [@raffashefc](https://github.com/raffashefc).
