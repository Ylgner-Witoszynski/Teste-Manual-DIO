# 📘 Documentação do Projeto — QA

### Fluxo de Trabalho | User Stories | Mind Map | Casos de Teste

Este repositório reúne toda a documentação desenvolvida para o desafio de QA, incluindo:

* Fluxo de trabalho completo
* Ciclo de vida do bug
* User stories
* Mind map
* Casos de teste (Step-by-step e BDD)

---

## 📂 Conteúdo da Documentação

### ✔️ 1. **Plano de Fluxo de Trabalho**

Documento que detalha como o time conduz:

* Organização e priorização das tarefas
* Etapas do desenvolvimento
* Transições entre status
* Comunicação entre áreas
* Critérios para definição de demandas

*Fluxo de trabalho

![Minha imagem](FluxoDeTrabalho.png)


*Ciclo de vida do Bug

![Minha imagem](CicloDeVidaBug.png)

---

### ✔️ 2. **User Stories**

Foram produzidas **duas user stories originais**, com descrição completa e critérios de aceitação em Gherkin.

---

## 📝 **User Story — Navegação com Opções da Conta**

**Como** usuário
**Quero** visualizar um menu com opções como *Conta*, *Meus Pedidos*, *Favoritos* e *Configurações*
**Para** acessar rapidamente as principais áreas da minha conta dentro da loja virtual

---

### ✔️ Cenários (Gherkin)

#### **Cenário 1 — Exibir aba de navegação**

```
Dado que o usuário acessa a página inicial
Quando a interface carregar
Então deve exibir uma aba de navegação
E essa aba deve conter: Conta, Meus Pedidos, Favoritos e Configurações
```

#### **Cenário 2 — Acessar área da conta**

```
Dado que o usuário está visualizando a aba de navegação
Quando clicar em "Conta"
Então deve ser redirecionado para a página de informações da conta
```

#### **Cenário 3 — Visualizar histórico de pedidos**

```
Dado que o usuário está na aba de navegação
Quando clicar em "Meus pedidos"
Então deve visualizar o histórico de pedidos vinculados à sua conta
```

#### **Cenário 4 — Acessar favoritos**

```
Dado que o usuário está na aba de navegação
Quando clicar em "Favoritos"
Então deve visualizar os produtos marcados como favoritos
```

#### **Cenário 5 — Alterar configurações**

```
Dado que o usuário está na aba de navegação
Quando clicar em "Configurações"
Então o sistema deve exibir a página de configurações da conta
```

---

### ✔️ 3. **Mind Map**

Mapa mental criado para visualizar:

* Atores
* Entradas
* Regras de negócio
* Fluxo esperado
* Cenários
* Dependências

*Mind Map User Story

![Minha imagem](Pesquisaefiltrodeprodutos.png)

---

## ✔️ 4. **Casos de Teste — Step-by-Step**

### 🔎 **Caso de Teste 1 — Exibição da barra de pesquisa**

**Objetivo:** validar se a barra de pesquisa aparece corretamente.
**Pré-condição:** página inicial carregada.

| Passo | Ação                        | Dados       | Resultado Esperado                |
| ----- | --------------------------- | ----------- | --------------------------------- |
| 1     | Acessar a página principal  | URL da home | Página deve carregar corretamente |
| 2     | Verificar barra de pesquisa | —           | Barra deve estar visível no topo  |

---

### 🔎 **Caso de Teste 2 — Pesquisar produto pelo nome**

**Objetivo:** validar pesquisa textual.
**Pré-condição:** barra de pesquisa disponível.

| Passo | Ação              | Dados      | Resultado Esperado                              |
| ----- | ----------------- | ---------- | ----------------------------------------------- |
| 1     | Localizar a barra | —          | Barra deve estar disponível                     |
| 2     | Digitar termo     | "camiseta" | Campo deve registrar o texto                    |
| 3     | Clicar em buscar  | "camiseta" | Sistema deve iniciar a busca                    |
| 4     | Ver resultados    | "camiseta" | Listagem de produtos relacionados deve aparecer |

---

## ✔️ 5. **Casos de Teste — BDD (Gherkin)**

### **Cenário 1 — Criar conta**

```
Given que o usuário está na plataforma
When selecionar "Criar Conta"
Then o sistema deve exibir o formulário de cadastro
And todos os campos obrigatórios devem estar disponíveis
```

### **Cenário 2 — Campos obrigatórios não preenchidos**

```
Given que o usuário está no formulário de criação de conta
When enviar o formulário sem preencher os campos obrigatórios
Then o sistema deve exibir mensagens de validação
And o envio deve ser bloqueado
```

---

## 🧩 Observações Importantes

✔ Toda a documentação proposta no desafio está incluída neste repositório.

✔ A versão final deve ser exportada para **PDF** para entrega oficial.

✔ O texto foi revisado para garantir **originalidade, clareza e padronização profissional**.

---

## 👤 Autor

**Ylgner Witoszynski**
Documentação desenvolvida para prática de **QA**, **testes de software**, **criação de user stories**, **modelo BDD**, **casos de teste** e **boas práticas de documentação técnica**.

---

✅ Reorganizar por pastas
✅ Criar README principal para o repositório inteiro
