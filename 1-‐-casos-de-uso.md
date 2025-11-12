# 📚 Casos de Uso – Sistema de Gerenciamento de Elevadores

Este documento descreve os **16 casos de uso** que compõem o sistema, divididos em **Núcleo Operacional** e **Núcleo Administrativo**.

---

## 🔸 Núcleo Operacional

### UC_01 – Solicitar transporte
**Atores:** Passageiro  
**Pré-condição:** Elevador operacional (não bloqueado ou em modo emergência)  
**Pós-condição:** Chamada inserida na fila correta  

**Fluxo principal:**
1. Passageiro informa andar de destino no terminal.  
2. Sistema identifica qual grupo de elevadores atende o andar.  
3. Sistema designa o elevador disponível.  
4. Sistema exibe ao passageiro qual elevador atenderá a chamada.

**Fluxos alternativos:**
- Andar bloqueado → mensagem “Andar temporariamente indisponível”.  
- Nenhum elevador disponível → mensagem “Nenhum elevador disponível”.

---

### UC_02 – Realizar autenticação VIP
**Atores:** Passageiro VIP, Sistema de Reconhecimento Facial  
**Pré-condição:** Andar VIP selecionado  
**Pós-condição:** Acesso liberado ao andar VIP  

**Fluxo principal:**
1. Sistema ativa câmera e solicita olhar para o sensor.  
2. Captura imagem facial.  
3. Envia imagem ao sistema de reconhecimento facial.  
4. Sistema facial retorna identidade validada.  
5. Sistema libera acesso VIP e exibe confirmação.

**Fluxos alternativos:**
- Falha de comunicação → “Falha temporária no reconhecimento”.  
- Passageiro não é VIP → “Convidado sem credencial VIP”.

---

### UC_03 – Notificar e parar por excesso de peso
**Atores:** Passageiro, Sensor de peso  
**Pré-condição:** Elevador carregado  
**Pós-condição:** Operação bloqueada  

**Fluxo principal:**
1. Sensor registra peso atual.  
2. Sistema compara com limite máximo.  
3. Sistema imobiliza elevador.  
4. Exibe mensagem “Excesso de peso”.

**Fluxo alternativo:**  
- Falha no sensor → sistema bloqueia partida e exibe mensagem de falha.

---

### UC_04 – Exibir andar atual e próximas paradas
**Atores:** Passageiro  
**Pré-condição:** Display interno operacional  
**Pós-condição:** Informações exibidas em tempo real  

**Fluxo principal:**
1. Sistema coleta o andar atual.  
2. Display exibe andar atual.  
3. Display mostra próximas paradas.  
4. Atualiza automaticamente conforme mudanças.

---

### UC_05 – Exibir andar atual e sentido
**Atores:** Passageiro  
**Pré-condição:** Display externo operacional  
**Pós-condição:** Passageiro visualiza posição e direção do elevador  

**Fluxo principal:**
1. Passageiro solicita transporte.  
2. Sistema atualiza posição e sentido.  
3. Display externo exibe informações.  
4. Atualização contínua enquanto o elevador se move.

---

### UC_06 – Tratar situação de incêndio
**Atores:** Sensor de incêndio  
**Pré-condição:** Sinal detectado  
**Pós-condição:** Elevadores parados no térreo com portas abertas  

**Fluxo principal:**
1. Sistema recebe evento de incêndio.  
2. Cancela todas as chamadas.  
3. Envia elevadores ao térreo.  
4. Mantém portas abertas.  
5. Bloqueia novas chamadas.

**Fluxo alternativo:**  
- Elevador já no térreo → apenas abre portas e exibe mensagem de emergência.

---

### UC_07 – Tratar emergência
**Atores:** Sensor de emergência  
**Pré-condição:** Sinal detectado  
**Pós-condição:** Elevador parado no andar mais próximo, operação suspensa  

**Fluxo principal:**
1. Sistema identifica elevador e posição.  
2. Calcula andar mais próximo.  
3. Move elevador até ele.  
4. Abre portas e exibe mensagem de emergência.  
5. Após evacuação, fecha portas e fica inoperante.

---

### UC_08 – Encaminhar elevador ao andar X
**Atores:** Usuário Controlador  
**Pré-condição:** Usuário autenticado, elevador operando  
**Pós-condição:** Elevador direcionado ao andar X  

**Fluxo principal:**
1. Controlador acessa painel.  
2. Seleciona elevador e andar X.  
3. Confirma operação.  
4. Sistema direciona e registra log.

**Fluxos alternativos:**  
- Elevador já no andar → mensagem “já se encontra no andar desejado”.  
- Elevador bloqueado → mensagem “elevador bloqueado”.

---

## 🔹 Núcleo Administrativo

### UC_09 – Bloquear elevador
**Atores:** Usuário Controlador  
**Pré-condição:** Elevador vazio e usuário autenticado  
**Pós-condição:** Elevador bloqueado  

**Fluxo principal:**
1. Controlador seleciona elevador.  
2. Confirma bloqueio.  
3. Sistema altera estado para bloqueado e registra log.

**Fluxo alternativo:** elevador já bloqueado.

---

### UC_10 – Liberar elevador
**Atores:** Usuário Controlador  
**Pré-condição:** Elevador bloqueado  
**Pós-condição:** Elevador liberado  

**Fluxo principal:**
1. Controlador seleciona elevador.  
2. Confirma liberação.  
3. Sistema altera estado e registra log.

**Fluxo alternativo:** elevador já liberado.

---

### UC_11 – Fazer login
**Atores:** Usuário Controlador, Usuário Master  
**Pré-condição:** Sistema disponível, usuário cadastrado  
**Pós-condição:** Sessão ativa e permissões aplicadas  

**Fluxo principal:**
1. Usuário informa login/senha.  
2. Sistema valida credenciais e perfil.  
3. Concede acesso e registra log.

**Fluxos alternativos:**  
- Credenciais inválidas → mensagem de erro.  
- Credenciais incorretas → permitir nova tentativa.

---

### UC_12 – Configurar elevadores por faixa de andares
**Atores:** Usuário Master  
**Pré-condição:** Autenticação válida  
**Pós-condição:** Faixas configuradas e registradas  

**Fluxo principal:**
1. Master define elevadores e faixas de andares.  
2. Sistema valida e salva configuração.  
3. Registra log auditável.

**Fluxo alternativo:** configuração inválida → erro exibido.

---

### UC_13 – Cadastrar usuário
**Atores:** Usuário Master  
**Pré-condição:** Autenticado como Master  
**Pós-condição:** Novo usuário cadastrado  

**Fluxo principal:**
1. Informa dados do novo usuário.  
2. Define tipo de perfil.  
3. Sistema registra e gera log.

**Fluxo alternativo:** duplicidade de cadastro.

---

### UC_14 – Editar usuário
**Atores:** Usuário Master  
**Pré-condição:** Usuário existente  
**Pós-condição:** Dados atualizados  

**Fluxo principal:**
1. Seleciona usuário.  
2. Altera atributos.  
3. Confirma e registra log.

---

### UC_15 – Excluir usuário
**Atores:** Usuário Master  
**Pré-condição:** Usuário existente  
**Pós-condição:** Usuário removido  

**Fluxo principal:**
1. Seleciona usuário.  
2. Solicita exclusão e confirma.  
3. Sistema exclui e registra log.

---

### UC_16 – Gerar logs auditáveis
**Atores:** Usuário Master, Usuário Controlador  
**Pré-condição:** Logs existentes  
**Pós-condição:** Logs exibidos e nova auditoria registrada  

**Fluxo principal:**
1. Acessa funcionalidade de logs.  
2. Aplica filtros e pesquisa.  
3. Sistema exibe registros.  
4. Registra nova auditoria.

---

> 📄 *Documento consolidado de casos de uso do Sistema de Gerenciamento de Elevadores (UC_01–UC_16).*  
