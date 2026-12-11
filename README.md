# Sistema de Gestão de Centro de Exames Médicos

Sistema desktop em **Java Swing** para administrar médicos, especialidades e usuários de um centro de exames. Projeto acadêmico construído em camadas, com persistência em **MySQL via JDBC**, validações de negócio e interface bilíngue (português/inglês).

## Visão geral

| Item | Detalhe |
| --- | --- |
| Linguagem | Java 8+ |
| Interface | Swing (Look and Feel Nimbus, com fallback) |
| Persistência | MySQL 8 + JDBC (MySQL Connector/J) |
| Arquitetura | Camadas: `visão` → `modelo` → `persistência`, com `util` transversal |
| Autenticação | Usuários ativos/inativos e senhas com hash SHA-256 no banco |
| Internacionalização | `ResourceBundle` com(pt_BR) e en |

## Funcionalidades

- **Login** com verificação de usuário ativo e senha armazenada como `SHA2(..., 256)` — a aplicação nunca grava a senha em texto puro.
- **Cadastro de médicos** com nome, e-mail, CRM, CPF, valor da consulta e especialidade; verificação de duplicidade de CPF e CRM antes de salvar.
- **Cadastro de especialidades e usuários** com edição, exclusão e controle de ativo/inativo.
- **Listagem de médicos** com pesquisa parcial por nome, CPF ou CRM e ordenação por nome, CRM, especialidade ou valor (crescente/decrescente).
- **Validações de formulário**: CPF com cálculo dos dois dígitos verificadores, formato de e-mail, CRM numérico de 1 a 7 dígitos, valores monetários com vírgula ou ponto e `DocumentFilter` que bloqueia caracteres inválidos durante a digitação.
- **Troca de idioma em tempo de execução** via arquivos `.properties`.

## Modelo de dados

```
usuario (IdUsuario, nome, username, senha_hash, ativo)
especialidade (IdEspecialidade, NomeEspecialidade, descricao)
medico (id, nome, email, valor_consulta, crm, cpf, especialidade_id FK)
```

A relação `medico → especialidade` é many-to-one com `FOREIGN KEY`; `username`, `cpf` e `crm` têm restrições `UNIQUE`. O script `BANCO_DADOS/centro_exames.sql` cria o banco, o usuário de aplicação e dados de teste.

## Estrutura do código

```
CentroExames/src/
  principal/    SistemaMedico — ponto de entrada, idioma e Look and Feel
  visao/        TelaLogin, TelaMenuPrincipal, TelaGerenciarMedicos,
                TelaGerenciarEspecialidades, TelaGerenciarUsuarios,
                TelaListagemMedicos
  modelo/       Medico, Especialidade, Usuario
  persistencia/ DatabaseConnector e Repositorio{Medico,Especialidade,Usuario}
  util/         ValidationUtils, Idioma, Ui
  recursos/     mensagens.properties, mensagens_pt_BR.properties, mensagens_en.properties
CentroExames/lib/mysql-connector-j.jar   driver JDBC (já incluído)
BANCO_DADOS/centro_exames.sql            schema + dados de teste
```

## Decisões técnicas

- **SQL parametrizado**: todas as consultas usam `PreparedStatement`. O campo de ordenação vem de uma lista fixa no repositório (não é concatenado diretamente da tela), evitando injeção de SQL.
- **try-with-resources**: conexões, `PreparedStatement` e `ResultSet` são sempre fechados, inclusive em caso de erro.
- **Validação no domínio e na interface**: `ValidationUtils` concentra as regras; os campos usam filtros de documento para impedir entrada inválida antes do envio.
- **Configuração por ambiente**: `DatabaseConnector` lê `DB_URL`, `DB_USER` e `DB_PASS` do ambiente, com valores padrão para o banco local de teste.
- **i18n desacoplado**: textos da interface ficam em `.properties`, não no código das telas.

## Como executar

### 1. Banco de dados

Requer MySQL 8. Execute o script:

```powershell
mysql -u root -p < BANCO_DADOS\centro_exames.sql
```

Ele cria o banco `centro_exames`, o usuário `centro_user` e os dados de teste. Para usar outro usuário/senha, defina as variáveis de ambiente antes de rodar o sistema:

```powershell
$env:DB_USER = "meu_usuario"
$env:DB_PASS = "minha_senha"
$env:DB_URL  = "jdbc:mysql://localhost:3306/centro_exames?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8"
```

Logins de teste: `admin` / `troque-esta-senha` e `maria` / `troque-esta-senha`. O usuário `inativo` existe para demonstrar o bloqueio de acesso. Troque a senha antes de usar o sistema.

### 2. Aplicação

```powershell
javac -encoding UTF-8 -cp "CentroExames\lib\mysql-connector-j.jar" -d out (Get-ChildItem CentroExames\src -Recurse -Filter *.java).FullName
java -cp "out;CentroExames\lib\mysql-connector-j.jar;CentroExames\src" principal.SistemaMedico
```

No Eclipse: `File > Import > General > Existing Projects into Workspace > CentroExames`, depois **Run As > Java Application** em `src/principal/SistemaMedico.java`.

## Possíveis evoluções

- Substituir SHA-256 por BCrypt (com salt por usuário).
- Migrar para Maven/Gradle e gerenciar o driver JDBC como dependência.
- Escrever testes unitários das regras de validação e dos repositórios.
- Extrair a conexão para um pool (HikariCP) e separar a lógica de negócio das telas em uma camada de serviço.

## Observações

Os dados do script SQL são fictícios e servem apenas para testes locais. As credenciais de exemplo não devem ser reutilizadas em produção.

**Autor:** João Vitor Silva Martins · [GitHub](https://github.com/JoaoVitorS2310)
