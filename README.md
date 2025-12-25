# 🧾 Usando 2 (ou mais) contas GitHub no Windows (SSH)

![Platform](https://img.shields.io/badge/Platform-Windows-blue) ![SSH](https://img.shields.io/badge/SSH-ed25519-green) ![Status](https://img.shields.io/badge/Status-Ready-brightgreen) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

> Este passo-a-passo mostra **como configurar duas contas GitHub no mesmo Windows** usando SSH (chaves ED25519), com atenção a todos os detalhes que costumam causar problemas: nomes de arquivo, localização, `~/.ssh/config`, `IdentityFile`, testes e resolução de problemas.

---

## Por que usar SSH com múltiplas chaves?

* HTTPS + Credential Manager causa conflito quando tem múltiplas contas.
* SSH permite ter **uma chave por conta** e usar um `Host`/apelido no `~/.ssh/config` para escolher a chave correta por repositório.

---

## Pré-requisitos

* Git instalado (Git Bash recomendado).
* Acesso ao terminal Git Bash.
* Contas GitHub 1 e 2 com e-mail acesso.

---

## Resumo do que vamos criar

* `~/.ssh/id_github_conta1` (privada) + `id_github_conta1.pub` (pública)
* `~/.ssh/id_github_conta2` (privada) + `id_github_conta2.pub` (pública)
* `~/.ssh/config` com dois `Host` apelidos (`github-conta1`, `github-conta2`)
* Remotes dos repositórios apontando para `git@github-contaX:usuario/repo.git`

---

## 1) Gerar as chaves (exemplo para Conta 1 e Conta 2)

> **Importante:** sempre informe o caminho completo ou use `-f` para não salvar a chave no diretório atual por engano.

### Conta 1 (pessoal)

```bash
ssh-keygen -t ed25519 -C "email_conta1@exemplo.com" -f ~/.ssh/id_github_conta1
# Opcional: deixar sem passphrase para não digitar senha sempre
```

### Conta 2 (trabalho/cliente)

```bash
ssh-keygen -t ed25519 -C "email_conta2@exemplo.com" -f ~/.ssh/id_github_conta2
```

**O que esses comandos criam:**

* `~/.ssh/id_github_conta1` (privada)
* `~/.ssh/id_github_conta1.pub` (pública)
* `~/.ssh/id_github_conta2` (privada)
* `~/.ssh/id_github_conta2.pub` (pública)

> Se por engano você digitou apenas um nome sem caminho (ex: `id_github_contaempresa`) e salvou fora de `~/.ssh`, mova com `mv id_github_contaempresa* ~/.ssh/` ou gere novamente com `-f`.

---

## 2) Proteja as permissões (boa prática)

```bash
chmod 600 ~/.ssh/id_github_conta1
chmod 600 ~/.ssh/id_github_conta2
chmod 600 ~/.ssh/config   # se existir
```

> Em Windows usando Git Bash, `chmod` ajuda o SSH a aceitar as chaves. Nem sempre é obrigatório, mas é recomendado.

---

## 3) Criar / editar `~/.ssh/config`

Crie (ou edite) `~/.ssh/config` e **cole** o bloco abaixo. Os `Host` são apelidos que você inventa — não são nomes do GitHub.

```ini
# Conta pessoal
Host github-pessoal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_github_conta1

# Conta trabalho
Host github-trabalho
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_github_conta2
```

**Regras importantes:**

* `IdentityFile` aponta **para a chave privada** (sem `.pub`).
* `Host` é o apelido local que você usará nas URLs SSH (`git@github-trabalho:usuario/repo.git`).
* `HostName` **sempre** `github.com` (a menos que use GitHub Enterprise).

---

## 4) Subir as chaves públicas para cada conta GitHub

No GitHub (cada conta):

1. Vá em **Settings → SSH and GPG keys**
2. Clique em **New SSH key**
3. **Key type:** selecione **Authentication Key**
4. Cole o conteúdo de `~/.ssh/id_github_contaX.pub`

```bash
cat ~/.ssh/id_github_conta2.pub  # copie e cole no GitHub
```

---

## 5) Ajustar o remote do repositório (o que determina para qual conta vai o push)

Cada repositório aponta para uma URL remote diferente. É isso que define qual chave será usada.

### Exemplo — projeto da conta trabalho

```bash
git remote set-url origin git@github-trabalho:ALOBEXPRESS/meu-repo.git
```

### Exemplo — projeto pessoal

```bash
git remote set-url origin git@github-pessoal:meuuser/meu-repo-pessoal.git
```

**Verifique com:**

```bash
git remote -v
# Deve mostrar git@github-trabalho:... ou git@github-pessoal:...
```

---

## 6) Testar a autenticação SSH

Teste separadamente cada Host/apelido:

```bash
ssh -T git@github-trabalho
ssh -T git@github-pessoal
```

**Resposta esperada:**

```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

Se pedir confirmação sobre a autenticidade do host ("Are you sure..."), digite `yes` para adicionar `github.com` aos `known_hosts`.

---

## 7) Comandos úteis de diagnóstico

* Ver verbose do SSH (útil se algo falhar):

```bash
ssh -vT git@github-trabalho
```

* Ver conteúdo da pasta `.ssh`:

```bash
ls -la ~/.ssh
```

* Mostrar public key:

```bash
cat ~/.ssh/id_github_conta2.pub
```

---

## 8) Evitar erros comuns

* **Não** coloque `.pub` no `IdentityFile`.
* **Não** sobrescreva `~/.ssh/id_ed25519` se quiser manter a chave anterior. Use `-f ~/.ssh/nome_personalizado`.
* Se `ssh-keygen` salvou no diretório atual (porque você digitou apenas `id_nome`), mova para `~/.ssh`.
* `Host` no `config` **tem que bater exatamente** com o que você usa no `git remote` (ex: `github-trabalho`).
* `ssh -T` é só para testar; **não é** o comando que troca conta para `git push`.

---

## 9) Trabalhando com repositórios já clonados por HTTPS

Se um repo já estiver configurado com HTTPS e você quiser usar SSH:

```bash
git remote set-url origin git@github-trabalho:usuario/repositorio.git
```

Se estiver usando Credential Manager (credenciais armazenadas no Windows) e quiser remover conflitos, abra o **Credential Manager** e remova as credenciais de `github.com` relacionadas a HTTPS.

---

## 10) Configurar autor por repositório (evita commits com email/autor errado)

Dentro do repositório:

```bash
# para projeto trabalho
git config user.name "ALOBEXPRESS"
git config user.email "empresaalob@gmail.com"

# para projeto pessoal
git config user.name "Seu Nome"
git config user.email "seu_email_pessoal@example.com"
```

---

## 11) Exemplo completo de fluxo (rapido)

1. Gerar chaves: `ssh-keygen -t ed25519 -f ~/.ssh/id_github_conta2 -C "email@ex.com"`
2. Adicionar pub no GitHub (Authentication Key)
3. Criar `~/.ssh/config` com `Host` apelido apontando para `IdentityFile` correto
4. `git remote set-url origin git@github-trabalho:usuario/repo.git`
5. `git push`

---

## 12) Quando usar HTTPS em vez de SSH

Use HTTPS se:

* Você precisa de um método simples para colaboradores ocasionais.
* Você não pode usar chaves SSH (política da empresa).

Mas para múltiplas contas e workflows profissionais, **SSH é superior**.

---

## 13) Troubleshooting rápido

* `Could not resolve hostname github-trabalho`: o `Host` não está definido no `~/.ssh/config` ou o arquivo `config` não está no lugar/sem permissão.
* `Permission denied (publickey)`: chave pública não adicionada no GitHub ou `IdentityFile` errado.
* `Host key verification failed`: delete a entrada em `~/.ssh/known_hosts` para github.com e tente conectar de novo (apenas se você entender o que está fazendo).

---

## 14) Segurança e boas práticas

* Nunca compartilhe a chave **privada** (`id_github_conta2`).
* Use passphrase se desejar mais segurança.
* Faça backup das chaves privadas em local seguro (offline/encrypted).

---

## Licença

MIT © Você

---

Se quiser, posso:

* Gerar um `README.md` com exemplos já adaptados aos nomes das suas contas (basta me dizer os apelidos que quer usar: ex: `github-trabalho`, `github-pessoal`).
* Ou já salvar este arquivo no seu repositório (posso te guiar no push).

<!-- EOF -->
# github-gitbash-instructions
