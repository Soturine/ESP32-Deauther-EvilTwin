# 🎭 Guia Completo: Evil Twin Attack

## 🚀 Como Usar o Evil Twin Attack

### Passo 1: Preparação
1. **Conecte o ESP32** via USB
2. **Faça upload** do firmware: `pio run --target upload`
3. **Aguarde** o LED parar de piscar (inicialização completa)

### Passo 2: Acesso à Interface
1. **Conecte ao WiFi**: `ESP32-Deauther` 
2. **Senha**: `esp32wroom32`
3. **Navegador**: `http://192.168.4.1`

### Passo 3: Executando o Ataque
1. **Clique em "Rescan networks"** para detectar redes
2. **Escolha a rede alvo** (anote o número da lista)
3. **Clique em "🚀 Launch Evil Twin"**
4. **Digite o número da rede** na caixa "Network Number for Evil Twin"
5. **Clique em "🚀 Launch Evil Twin"**

### 📱 O que Acontece (Sequência Técnica):

```
Fase 1: DEAUTH (3 segundos)
├─ ESP32 envia frames de deautenticação
├─ Clientes são desconectados do AP real
└─ LED pisca rapidamente

Fase 2: CLONAGEM
├─ ESP32 para o deauth
├─ Cria AP falso idêntico ao real
├─ Mesmo SSID, mesmo canal
└─ Status: "Evil Twin ativo"

Fase 3: CAPTIVE PORTAL
├─ DNS server redireciona todo tráfego
├─ Clientes conectam ao AP falso
├─ Qualquer site → página de login
└─ Captive portal em porta 8080
```

### 🎯 Monitoramento de Resultados
1. **Acesse**: `http://192.168.4.1/credentials`
2. **Visualize**: Credenciais capturadas em tempo real
3. **Atualização**: Página atualiza automaticamente a cada 10s

### 🛑 Parando o Ataque
1. **Clique**: "🛑 Stop Evil Twin"
2. **Ou**: Reset físico do ESP32
3. **Resultado**: Volta ao modo normal

## 📊 Interface de Monitoramento

### Dashboard Principal (`/`)
- 📡 **Lista de redes** escaneadas
- 🎯 **Botões de ataque** (Deauth + Evil Twin)
- 📈 **Contador** de credenciais capturadas
- ⚙️ **Controles** de start/stop

### Página de Credenciais (`/credentials`)
- 🔐 **Lista completa** de usuários/senhas
- ⏰ **Timestamps** de cada captura
- 📊 **Estatísticas** em tempo real
- 🔄 **Auto-refresh** a cada 10 segundos

## 🔧 Troubleshooting

### Problema: "Evil Twin não aparece"
- **Solução**: Aguarde 30-60 segundos após iniciar
- **Causa**: ESP32 precisa varrer canais

### Problema: "Credenciais não aparecem"
- **Solução**: Verifique se captive portal está ativo
- **URL**: `http://192.168.4.1:8080` deve responder

### Problema: "Ataque não funciona"
- **Solução**: Rede alvo pode ter PMF (802.11w) ativo
- **Alternativa**: Teste com redes mais antigas

### Problema: "ESP32 trava"
- **Solução**: Reset físico (botão EN)
- **Causa**: Possível overflow de memória

## ⚡ Configurações Avançadas

### Modificar Tempo de Deauth
```cpp
// Em evil_twin.cpp, linha ~35
while (millis() - start_time < 3000) {  // 3 segundos padrão
    // Altere para 5000 = 5 segundos
    // Altere para 1000 = 1 segundo
}
```

### Modificar Porta do Captive Portal
```cpp
// Em evil_twin.cpp, linha ~11
WebServer captive_server(8080);  // Porta padrão
// Altere para 80, 8888, etc.
```

### Personalizar Página de Login
```cpp
// Em evil_twin.cpp, função generate_login_page()
// Modifique HTML, CSS e mensagens
```

## 🎨 Personalização da Interface

### Temas de Cores
A interface usa gradientes modernos:
- **Principal**: `#667eea` → `#764ba2`
- **Erro**: `#ff6b6b` → `#ee5a24`
- **Sucesso**: `#4CAF50`

### Emojis e Ícones
- 📶 **WiFi**: Conexão
- 🎭 **Máscara**: Evil Twin
- 🎯 **Alvo**: Deauth Attack
- 🔐 **Cadeado**: Credenciais
- ⚠️ **Aviso**: Alertas

## 📈 Estatísticas de Uso

### Métricas Coletadas
- **Total de credenciais**: `captured_count`
- **Timestamp**: Hora da captura
- **Status do sistema**: Ativo/Inativo
- **Rede alvo**: SSID clonado

### Logs no Serial Monitor
```
🎭 Iniciando Evil Twin Attack na rede 2
📋 Clonando rede: MinhaRede
📍 BSSID: AA:BB:CC:DD:EE:FF
📡 Canal: 6
🎯 Fase 1: Deautenticando clientes...
🎭 Fase 2: Criando AP falso...
✅ Evil Twin ativo: MinhaRede (Canal 6)
📡 Captive Portal: 192.168.4.1:8080
🎯 CREDENCIAL CAPTURADA #1: [admin] / [senha123]
```

## ⚠️ Avisos Legais e Éticos

### ❌ NÃO Use Para:
- Atacar redes que não são suas
- Atividades ilegais ou maliciosas
- Roubar credenciais reais
- Violar privacidade de terceiros

### ✅ Use Para:
- Testes em suas próprias redes
- Demonstrações educacionais
- Auditorias de segurança autorizadas
- Pesquisa em ambiente controlado

### 📚 Finalidade Educacional
Este projeto é destinado a:
- **Aprendizado** sobre segurança WiFi
- **Conscientização** sobre vulnerabilidades
- **Testes de penetração** éticos
- **Demonstrações** acadêmicas

---

## 🎯 Próximos Passos para Melhorias

### Funcionalidades Futuras
- [ ] **Handshake capture** para WPA/WPA2
- [ ] **Fake AP com internet** (via 4G/Ethernet)
- [ ] **Múltiplos APs falsos** simultâneos
- [ ] **Logs persistentes** em SPIFFS
- [ ] **Interface mobile-friendly**

### Otimizações
- [ ] **Menor uso de RAM**
- [ ] **Captive portal mais convincente**
- [ ] **Detecção anti-forensics**
- [ ] **Auto-scan de canais**

Enjoy your **ethical hacking** journey! 🎭🔐
