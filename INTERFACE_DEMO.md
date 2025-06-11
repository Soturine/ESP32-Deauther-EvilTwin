# 🎭 ESP32-Deauther com Evil Twin - Interface Visual

## 🌐 Interface Principal (http://192.168.4.1)

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32-Deauther                          │
├─────────────────────────────────────────────────────────────┤
│ 📡 Networks Found: 8                                       │
├─────────────────────────────────────────────────────────────┤
│ № │ SSID           │ Channel │ Encryption │ RSSI            │
├───┼────────────────┼─────────┼───────────┼─────────────────┤
│ 0 │ MinhaRede      │    6    │ WPA2_PSK  │ ████████ (-35)  │
│ 1 │ NET_VIZINHO    │   11    │ WPA2_PSK  │ ██████   (-55)  │
│ 2 │ WiFi_Casa      │    1    │ WPA2_PSK  │ █████    (-67)  │
│ 3 │ LIVE_TIM       │    6    │ WPA2_PSK  │ ███      (-78)  │
│...│ ...            │   ...   │    ...    │ ...             │
├─────────────────────────────────────────────────────────────┤
│                     [Rescan networks]                      │
├─────────────────────────────────────────────────────────────┤
│ Launch Deauth-Attack                                        │
│ Network Number: [____]  Reason code: [____]                │
│                    [Launch Attack]                         │
├─────────────────────────────────────────────────────────────┤
│ Eliminated stations: 23                                     │
├─────────────────────────────────────────────────────────────┤
│ Deauth all Networks                                         │
│ Reason code: [____]                                         │
│                    [Deauth All]                            │
├─────────────────────────────────────────────────────────────┤
│                   [Stop Deauth-Attack]                     │
├─────────────────────────────────────────────────────────────┤
│ 🎭 Evil Twin Attack                                         │
│ Network Number for Evil Twin: [____]                       │
│                  [🚀 Launch Evil Twin]                     │
├─────────────────────────────────────────────────────────────┤
│                  [🛑 Stop Evil Twin]                       │
├─────────────────────────────────────────────────────────────┤
│ 📊 Captured credentials: 3                                 │
└─────────────────────────────────────────────────────────────┘
```

## 🎭 Página do Evil Twin Attack

### Durante o Ataque:
```
┌─────────────────────────────────────────────────────────────┐
│                🎭 Evil Twin Attack                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│        ✅ Evil Twin Attack Iniciado!                       │
│                                                             │
│    🎯 Rede alvo: MinhaRede (Canal 6)                      │
│    📡 BSSID: AA:BB:CC:DD:EE:FF                             │
│                                                             │
│    Fases do ataque:                                         │
│    ✅ 1. Deautenticação de clientes (3s)                   │
│    🔄 2. Criando AP falso...                               │
│    ⏳ 3. Iniciando captive portal...                       │
│                                                             │
│              [🏠 Voltar ao Início]                         │
└─────────────────────────────────────────────────────────────┘
```

### Após Ativação:
```
┌─────────────────────────────────────────────────────────────┐
│                🎭 Evil Twin Ativo                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│           🟢 Evil Twin Attack Ativo!                       │
│                                                             │
│    📡 AP Falso: "MinhaRede" ativo                          │
│    🕸️ Captive Portal: 192.168.4.1:8080                    │
│    🎯 Aguardando conexões de vítimas...                    │
│                                                             │
│    Status:                                                  │
│    ✅ DNS hijacking ativo                                   │
│    ✅ Servidor HTTP rodando                                 │
│    ✅ Página de login pronta                                │
│                                                             │
│              [🏠 Voltar ao Início]                         │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Página de Credenciais (http://192.168.4.1/credentials)

```
┌─────────────────────────────────────────────────────────────┐
│              📊 Credenciais Capturadas                     │
├─────────────────────────────────────────────────────────────┤
│ 📈 Estatísticas                                             │
│ Total de Capturas: 3                                       │
│ Status: 🟢 Ativo                                            │
├─────────────────────────────────────────────────────────────┤
│ 🔐 Credenciais Interceptadas:                              │
├─────────────────────────────────────────────────────────────┤
│ # │ 👤 Usuário    │ 🔐 Senha      │ ⏰ Timestamp           │
├───┼───────────────┼───────────────┼────────────────────────┤
│ 1 │ admin         │ senha123      │ 0h 2m 15s             │
│ 2 │ user          │ password      │ 0h 5m 32s             │
│ 3 │ joao.silva    │ 123456789     │ 0h 8m 47s             │
├─────────────────────────────────────────────────────────────┤
│           [🏠 Voltar ao Início] [🔄 Atualizar]             │
└─────────────────────────────────────────────────────────────┘
```

## 🕸️ Captive Portal (Visão da Vítima)

### Quando a vítima tenta acessar qualquer site:

```
┌─────────────────────────────────────────────────────────────┐
│        📶 Conectar à Rede WiFi - MinhaRede                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                        📶                                   │
│                   [WiFi Icon]                              │
│                                                             │
│              Conectar à Rede WiFi                          │
│                                                             │
│         ┌─────────────────────────────────┐                │
│         │    🔗 MinhaRede                 │                │
│         │    Autenticação necessária      │                │
│         └─────────────────────────────────┘                │
│                                                             │
│    👤 Usuário da Rede:                                     │
│    [________________________]                              │
│                                                             │
│    🔐 Senha da Rede:                                       │
│    [________________________]                              │
│                                                             │
│              [🚀 Conectar à Rede]                         │
│                                                             │
│  ⚠️ Atenção: Esta rede requer autenticação adicional      │
│     para garantir a segurança da conexão.                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Após envio das credenciais (Erro simulado):

```
┌─────────────────────────────────────────────────────────────┐
│                    ❌ Erro de Autenticação                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                        ❌                                   │
│                   [Error Icon]                             │
│                                                             │
│              Erro de Autenticação                          │
│                                                             │
│   Credenciais inválidas ou rede temporariamente            │
│                  indisponível.                              │
│                                                             │
│        Redirecionando em 4 segundos...                     │
│                                                             │
│                    [Spinner]                               │
│                                                             │
│     Verifique suas credenciais e tente novamente.          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 🎯 Fluxo Visual do Ataque Completo

```
📱 VÍTIMA                     🎭 ESP32-DEAUTHER                📡 AP REAL
   │                             │                               │
   │ ✅ Conectado a "MinhaRede"  │                               │
   │ ◄───────────────────────────┼───────────────────────────────│
   │                             │                               │
   │                             │ 🎯 Inicia Evil Twin          │
   │                             │ 1. Clona dados da rede       │
   │                             │ 2. Envia deauth frames       │
   │ ❌ Recebe deauth falsificado │ ◄─────────────────────────────│
   │ (pensa que veio do AP real) │                               │
   │                             │                               │
   │ 🔄 Procura rede "conhecida" │ 📡 Cria AP falso             │
   │                             │ SSID: "MinhaRede"            │
   │                             │ Canal: 6 (mesmo do real)     │
   │                             │ Sem senha (captive portal)   │
   │                             │                               │
   │ 💡 "Achei MinhaRede!"       │                               │
   │ 🔗 Conecta ao ESP32         │ ◄─────────────────────────────│
   │ (pensa que é o AP real)     │                               │
   │                             │                               │
   │ 🌐 Tenta acessar google.com │ 🕸️ DNS hijacking ativo       │
   │ ────────────────────────────▶ │ Redireciona para captive   │
   │                             │ portal (192.168.4.1:8080)    │
   │                             │                               │
   │ 📄 Recebe página de login   │ ◄─────────────────────────────│
   │ (interface convincente)     │                               │
   │                             │                               │
   │ 👤 Digita: admin/senha123   │ 🎯 CAPTURA CREDENCIAIS!      │
   │ ────────────────────────────▶ │ Salva no array interno      │
   │                             │ Log: "CREDENCIAL #1"          │
   │                             │                               │
   │ ❌ Recebe "erro de login"   │ ◄─────────────────────────────│
   │ (simulado para não suspeitar)│                              │
   │                             │                               │
   │ 🔄 Tenta novamente...       │ 📊 Credenciais visíveis em   │
   │                             │ /credentials                  │
```

## 📈 Monitor Serial (Logs do ESP32)

```
[ESP32 Serial Monitor]
=====================================
ESP32-Deauther com Evil Twin v2.0
=====================================
✅ WiFi AP iniciado: ESP32-Deauther
✅ Evil Twin inicializado
✅ Interface web ativa: 192.168.4.1

🎭 Iniciando Evil Twin Attack na rede 0
📋 Clonando rede: MinhaRede
📍 BSSID: AA:BB:CC:DD:EE:FF
📡 Canal: 6
🎯 Fase 1: Deautenticando clientes...
Send 16 Deauth-Frames to: 11:22:33:44:55:66
Send 16 Deauth-Frames to: 77:88:99:AA:BB:CC
🎭 Fase 2: Criando AP falso...
✅ Evil Twin ativo: MinhaRede (Canal 6)
📡 Captive Portal: 192.168.4.1:8080
🕸️ Captive Portal ativo!
📄 Página de login servida
🔄 Redirecionamento captive portal
🎯 CREDENCIAL CAPTURADA #1: [admin] / [senha123]
📄 Página de login servida
🎯 CREDENCIAL CAPTURADA #2: [user] / [password]
📊 Total de credenciais capturadas: 2
```

---

**🎭 Evil Twin Attack implementado com sucesso!**
**Use responsavelmente para fins educacionais! 🔐**
