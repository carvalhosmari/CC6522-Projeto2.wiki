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

### 🔹 Núcleo Administrativo
| Código | Nome | Atores Envolvidos |
|--------|------|-------------------|
| UC_08 | Fazer login | Usuário Master / Controlador |
| UC_09 | Configurar elevadores por faixa de andares | Usuário Master |
| UC_10 | Cadastrar usuário | Usuário Master |
| UC_11 | Editar usuário | Usuário Master |
| UC_12 | Excluir usuário | Usuário Master |
| UC_13 | Gerar logs auditáveis | Usuário Master / Controlador |

---

## 🧠 Diagramas UML

A modelagem do sistema foi elaborada em UML, cobrindo os principais aspectos comportamentais e estruturais, contendo:

### 🔸 Diagramas de Classes
### 🔸 Diagramas de Sequência
### 🔸 Diagramas de Atividade
### 🔸 Diagramas de Estado
### 🔸 Diagramas de Componentes
