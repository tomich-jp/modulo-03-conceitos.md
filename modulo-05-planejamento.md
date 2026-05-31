# Módulo 05 — Planejamento e Estratégia de Teste

## Plano de Teste — Tela de Login EBAC

**Responsável:** João Pedro Tomich — QA  
**Ambiente:** Homologação  
**Versão:** 1.0  

---

## Objetivo
Garantir que o sistema de login funciona corretamente
para todos os cenários válidos e inválidos.

---

## Escopo

**O que será testado:**
- Login com credenciais válidas
- Login com credenciais inválidas
- Bloqueio após 3 tentativas incorretas
- Recuperação de senha
- Validação de campos obrigatórios

**O que NÃO será testado:**
- Performance do servidor
- Testes de segurança avançados
- Compatibilidade mobile

---

## Matriz de Risco

| Funcionalidade | Probabilidade | Impacto | Prioridade |
|---|---|---|---|
| Login válido | Baixa | Alto | 🔴 Alta |
| Login inválido | Média | Alto | 🔴 Alta |
| Bloqueio 3 tentativas | Média | Alto | 🔴 Alta |
| Recuperação de senha | Alta | Médio | 🟠 Média |
| Campos obrigatórios | Média | Médio | 🟠 Média |

---

## Casos de Teste

| CT | Cenário | Entrada | Resultado Esperado |
|---|---|---|---|
| CT01 | Login válido | E-mail e senha corretos | Redireciona ao Dashboard |
| CT02 | Senha inválida | E-mail válido + senha errada | "Usuário ou senha inválidos" |
| CT03 | E-mail inválido | E-mail inexistente | "Usuário não encontrado" |
| CT04 | Bloqueio | 3 tentativas erradas seguidas | Conta bloqueada por 15 min |
| CT05 | Campos vazios | Sem preencher nada | Mensagens de validação nos campos |

---

## Critérios de Entrada
- [ ] Ambiente de homologação estável
- [ ] Build disponível
- [ ] Massa de dados preparada
- [ ] Casos de teste aprovados pelo PO

## Critérios de Saída
- [ ] 100% dos casos executados
- [ ] Zero bugs críticos em aberto
- [ ] Relatório aprovado pelo PO
