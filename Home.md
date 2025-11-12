# 🏢 Sistema de Gerenciamento de Elevadores

## 📘 Visão Geral

O sistema tem como objetivo **gerenciar e monitorar o funcionamento de uma rede de elevadores**, abrangendo desde o uso por **passageiros e passageiros VIP**, até o controle e manutenção realizados por **usuários controladores** e **usuários master**.

O sistema garante **operações seguras**, **autenticação individualizada**, **geração de logs auditáveis** e **resposta automática a eventos de emergência** (incêndio, falhas e sobrepeso).

---

## 🧩 Atores Principais

| Ator | Descrição | Permissões principais |
|------|------------|-----------------------|
| **Passageiro** | Usuário comum que solicita transporte. | Solicitar transporte; visualizar posição e destino do elevador. |
| **Passageiro VIP** | Passageiro com acesso restrito a andares VIP. | Autenticação facial para liberação de acesso. |
| **Usuário Controlador** | Operador do sistema de controle. | Encaminhar, bloquear ou liberar elevadores. |
| **Usuário Master** | Administrador do sistema. | Gerenciar usuários, faixas de andares e logs auditáveis. |
| **Sensor de Peso** | Detecta sobrepeso e bloqueia operação. | Envia leituras de carga ao sistema. |
| **Sensores de Incêndio e Emergência** | Detectam situações críticas. | Disparam protocolos de segurança. |

---

## ⚙️ Casos de Uso

O sistema está dividido em **dois núcleos funcionais**:

### 🔸 Núcleo Operacional
| Código | Nome | Atores Envolvidos |
|--------|------|-------------------|
| UC_01 | Solicitar transporte | Passageiro |
| UC_02 | Realizar autenticação VIP | Passageiro VIP, Sistema Facial |
| UC_03 | Notificar e parar por excesso de peso | Sensor de peso |
| UC_04 | Exibir andar atual e próximas paradas | Passageiro |
| UC_05 | Exibir andar atual e sentido | Passageiro |
| UC_06 | Tratar situação de incêndio | Sensor de incêndio |
| UC_07 | Tratar emergência | Sensor de emergência |
| UC_08 | Encaminhar elevador ao andar X | Usuário Controlador |

### 🔹 Núcleo Administrativo
| Código | Nome | Atores Envolvidos |
|--------|------|-------------------|
| UC_09 | Bloquear elevador | Usuário Controlador |
| UC_10 | Liberar elevador | Usuário Controlador |
| UC_11 | Fazer login | Usuário Master / Controlador |
| UC_12 | Configurar elevadores por faixa de andares | Usuário Master |
| UC_13 | Cadastrar usuário | Usuário Master |
| UC_14 | Editar usuário | Usuário Master |
| UC_15 | Excluir usuário | Usuário Master |
| UC_16 | Gerar logs auditáveis | Usuário Master / Controlador |

---

## 🧠 Diagramas UML

A modelagem do sistema foi elaborada em UML, cobrindo os principais aspectos comportamentais e estruturais.

### 🔸 Diagramas de Sequência
Representam o fluxo de interação entre atores, sistema e periféricos.  
Foram gerados para os **16 casos de uso**, seguindo o padrão:

- Atores humanos com activation bar  
- Arquitetura simples com um bloco de sistema central  
- Mensagens e fluxos alternativos explícitos

### 🔸 Diagramas de Atividade (nível 1)
Mostram o **fluxo macro das operações** do núcleo operacional (UC_01–UC_08), descrevendo:
- tomadas de decisão básicas,
- laços de atualização,
- condições de evento (peso, incêndio, emergência).

### 🔸 Diagramas de Estado

#### 🧍 Usuário
Estados principais:
- `NãoAutenticado`
- `Autenticando`
- `Autenticado` (subestados: MenuPrincipal, Configurando, ControlandoElevador, etc.)
- `SessãoEncerrada`

Ações e eventos:
- `inserirCredenciais() / validarCredenciais()`
- `logout / fecharSessao()`
- `selecionarAndar() / enviarSolicitacao()`

#### 🏗️ Elevador
Estados principais:
- `Inativo`
- `Operacional` (subestados: Parado, Movendo, ExcessoDePeso, Emergência)
- `Bloqueado`
- `ModoIncêndio`
- `ForaDeServico`

Ações e eventos:
- `chamadaRecebida / definirDestino()`
- `sinalIncendio / enviarTodosAoTerreo()`
- `pesoExcedido / imobilizarElevador()`
- `comandoBloquear / alterarEstado("bloqueado")`

---

## 🧾 Logs e Auditoria

Toda ação administrativa e operacional é registrada:

- Login e logout de usuários  
- Bloqueio, liberação e direcionamento de elevadores  
- Configurações de faixas de andares  
- Operações de cadastro, edição e exclusão de usuários  
- Consultas de logs também geram novos registros de auditoria

---

## 🔐 Segurança

- Autenticação individualizada de usuários  
- Autorização por perfil (Master / Controlador / Passageiro)  
- Sessões encerradas automaticamente após inatividade  
- Restrições dinâmicas em andares bloqueados  
- Protocolo de contingência para incêndio e emergências  