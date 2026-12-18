# Laboratório de Ataques de Força Bruta com Medusa e Kali Linux

Projeto prático de cibersegurança desenvolvido em laboratório isolado, simulando ataques de força bruta contra serviços vulneráveis, analisando os resultados e documentando as medidas de prevenção correspondentes.

> **Aviso:** todos os testes foram realizados exclusivamente em ambiente controlado, com rede host-only no VirtualBox e máquinas virtuais vulneráveis criadas para fins educacionais (Metasploitable 2 e DVWA). Nenhum sistema de produção ou de terceiros foi acessado. Este material tem finalidade educacional, voltada ao aprendizado de segurança ofensiva e defensiva.

## Sumário

- [Objetivo](#objetivo)
- [Ambiente de testes](#ambiente-de-testes)
- [Reconhecimento inicial](#reconhecimento-inicial)
- [Wordlists utilizadas](#wordlists-utilizadas)
- [Ataques realizados](#ataques-realizados)
  - [1. Força bruta em FTP](#1-força-bruta-em-ftp)
  - [2. Automação de tentativas em formulário web (DVWA)](#2-automação-de-tentativas-em-formulário-web-dvwa)
  - [3. Password spraying em SMB](#3-password-spraying-em-smb)
- [Medidas de mitigação](#medidas-de-mitigação)
- [Aprendizados](#aprendizados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Referências](#referências)
- [Autor](#autor)

## Objetivo

Compreender na prática como funcionam ataques de força bruta contra diferentes serviços — FTP, formulário web e SMB — utilizando o Kali Linux como máquina atacante e o Medusa como ferramenta principal.

Além de executar os testes, o objetivo foi analisar por que cada ataque funciona, quais erros podem gerar falsos positivos e quais medidas de mitigação reduzem esse risco em um ambiente real.

## Ambiente de testes

| Item | Detalhe |
| --- | --- |
| Hypervisor | VirtualBox |
| Rede | Host-only, isolada da rede real |
| Máquina atacante | Kali Linux |
| Máquina alvo | Metasploitable 2 |
| Aplicação web vulnerável | DVWA, rodando na máquina alvo |
| Ferramenta principal | Medusa |
| Reconhecimento | Nmap |
| Enumeração SMB | enum4linux |
| Validação SMB | smbclient |

> Substitua os IPs de exemplo pelos IPs das suas máquinas virtuais.

## Reconhecimento inicial

Antes de qualquer teste, fiz um escaneamento de portas e serviços na máquina alvo:

```bash
nmap -sV 192.168.56.10
```

Isso permitiu identificar os serviços relevantes para o laboratório:

- **FTP** — porta 21
- **HTTP / DVWA** — porta 80
- **SMB** — portas 139 e 445

Essa etapa é importante porque evita testar serviços que não existem no alvo e ajuda a escolher o módulo correto do Medusa para cada cenário.

## Wordlists utilizadas

Criei wordlists simples, apenas para fins didáticos, com usuários e senhas comuns ou fracas.

### `users.txt`

```text
msfadmin
admin
user
root
```

### `pass.txt`

```text
msfadmin
password
123456
qwerty
```

Para o cenário SMB, criei listas adicionais a partir da enumeração de usuários:

### `smb_users.txt`

```text
user
msfadmin
service
```

### `senhas_spray.txt`

```text
password
123456
Welcome123
msfadmin
```

## Ataques realizados

### 1. Força bruta em FTP

#### Comando

```bash
medusa -h 192.168.56.10 -U users.txt -P pass.txt -M ftp -t 6
```

#### Explicação dos parâmetros

| Parâmetro | Significado |
| --- | --- |
| `-h` | Endereço do host alvo |
| `-U` | Wordlist de usuários |
| `-P` | Wordlist de senhas |
| `-M` | Módulo do Medusa para o serviço testado |
| `-t` | Número de tentativas simultâneas |

#### Resultado

> **Exemplo de resultado para demonstração:** foram testadas 16 combinações de usuário e senha e uma credencial fraca de exemplo foi encontrada.

```text
ACCOUNT FOUND: [exemplo] Host: 192.168.56.10 User: msfadmin Password: msfadmin [SUCCESS]
```

#### Análise

Quando a senha é igual ao nome de usuário, ou é uma senha muito comum, o ataque encontra a credencial nas primeiras combinações. O problema não é só a ferramenta: é a ausência de senha forte e de bloqueio após tentativas repetidas.



### 2. Automação de tentativas em formulário web (DVWA)

#### Comando

```bash
medusa -h 192.168.56.10 -U users.txt -P pass.txt -M http -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
```

#### Como funciona

- `^USER^` é substituído por cada usuário da wordlist.
- `^PASS^` é substituído por cada senha da wordlist.
- `F=Login failed` informa ao Medusa qual texto aparece quando o login falha.

#### Erro comum e falso positivo

Um erro comum é separar os parâmetros do formulário em várias chamadas `-m`, por exemplo `-m PAGE:`, `-m FORM:` e `-m FAIL-`. Nesse caso, o Medusa pode não reconhecer a condição de falha e marcar até senhas erradas como `[SUCCESS]`.

Isso gera um **falso positivo**: a ferramenta parece ter encontrado várias credenciais válidas, mas na verdade ela apenas não soube identificar o login recusado.

A sintaxe correta usa um único parâmetro `-m FORM:"..."`, com caminho, campos do formulário e condição de falha na mesma string.

> Dependendo da configuração do DVWA, também pode ser necessário ajustar o nível de segurança para baixo e considerar o cookie de sessão.

#### Resultado

> **Exemplo de resultado para demonstração:** sem a condição de falha correta, o teste pode gerar falso positivo. Por isso, toda credencial encontrada deve ser validada manualmente.

#### Análise

Esse cenário mostra que resultado de ferramenta automatizada nunca deve ser aceito sem conferência. Antes de afirmar que uma credencial é válida, é preciso testar o login manualmente.



### 3. Password spraying em SMB

#### Passo 1 — Enumeração

```bash
enum4linux -a 192.168.56.10 | tee enum4_output.txt
```

O `enum4linux -a` faz uma enumeração ampla do serviço SMB, incluindo usuários, compartilhamentos, grupos e política de senhas. A saída foi salva em arquivo com `tee` para consulta posterior.



#### Passo 2 — Wordlists a partir da enumeração

Com os usuários encontrados, montei as listas do teste:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```



#### Passo 3 — Ataque

```bash
medusa -h 192.168.56.10 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2
```

Essa técnica é chamada de **password spraying**: em vez de testar muitas senhas contra um único usuário, testa-se poucas senhas comuns contra vários usuários. Isso reduz o risco de bloqueio de uma conta específica por excesso de tentativas.

| Parâmetro | Significado |
| --- | --- |
| `-U` | Lista de usuários enumerados |
| `-P` | Lista curta de senhas comuns |
| `-M smbnt` | Módulo SMB do Medusa |
| `-t 2` | Duas tentativas simultâneas |

#### Resultado

> **Exemplo de resultado para demonstração:** o password spraying encontrou uma credencial fraca de exemplo e o acesso foi validado listando os compartilhamentos.

```text
ACCOUNT FOUND: [exemplo] Host: 192.168.56.10 User: msfadmin Password: msfadmin [SUCCESS]
```



#### Passo 4 — Validação manual

Depois do achado, validei o acesso manualmente listando os compartilhamentos:

```bash
smbclient -L //192.168.56.10 -U msfadmin
```

Essa validação confirma se a credencial realmente funciona e quais compartilhamentos estão acessíveis, em vez de confiar apenas na saída da ferramenta.



#### Análise

Credencial padrão reutilizada é um risco sério, principalmente quando dá acesso a compartilhamento administrativo. Em ambiente real, isso pode virar ponto de entrada para movimentação lateral na rede.

## Medidas de mitigação

| Serviço | Vulnerabilidade | Mitigação recomendada |
| --- | --- | --- |
| FTP | Senha fraca, senha igual ao usuário, sem bloqueio de tentativas | Senhas fortes, desabilitar login anônimo, usar SFTP/FTPS, bloquear IP após tentativas repetidas |
| Web | Formulário de login sem limite de tentativas | CAPTCHA, rate limiting, bloqueio temporário, autenticação multifator (MFA) |
| Web / ferramentas | Falso positivo por erro de configuração | Validar manualmente todo achado antes de confirmar a vulnerabilidade |
| SMB | Enumeração exposta e credencial padrão | Trocar credenciais padrão, restringir enumeração anônima, desabilitar SMBv1, segmentar a rede e monitorar logs |
| Geral | Senhas reutilizadas em vários serviços | Política de senha forte, cofre de senhas, MFA e revisão periódica de acessos |

## Aprendizados

- No FTP, senha igual ao usuário cai nas primeiras tentativas.
- No SMB, enumerar usuários antes do teste torna o ataque muito mais direcionado.
- Password spraying é diferente de força bruta tradicional: poucas senhas, muitos usuários.
- Credencial padrão pode dar acesso maior do que o esperado, inclusive a compartilhamento administrativo.
- No DVWA, um erro de sintaxe fez a ferramenta reportar sucesso onde não havia, mostrando a importância da validação manual.
- A defesa não depende de uma medida só: senha forte, MFA, limite de tentativas, monitoramento e segmentação trabalham juntos.

## Estrutura do repositório

```text
.
├── README.md
└── wordlists/
    ├── users.txt
    ├── pass.txt
    ├── smb_users.txt
    └── senhas_spray.txt
```

## Referências

- Medusa — documentação oficial
- Kali Linux — site oficial
- DVWA — Damn Vulnerable Web Application
- Nmap — manual oficial
- enum4linux — documentação do projeto

## Autor

**Robson Dias**

Estudante de Análise e Desenvolvimento de Sistemas na UNISUAM, com experiência em suporte técnico e estudos em infraestrutura e cibersegurança.

- GitHub: https://github.com/robsondev98
- LinkedIn: https://www.linkedin.com/in/robson-dias-21688b362
