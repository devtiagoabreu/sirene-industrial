# 🚨 Sirene Industrial IoT com ESP8266

Um projeto maker que transformou uma sirene industrial antiga em um sistema inteligente de controle de turnos, desenvolvido como uma forma divertida de espairecer do desenvolvimento corporativo.

![Sirene IoT](https://img.shields.io/badge/ESP8266-Sirene_Industrial-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Cost](https://img.shields.io/badge/Custo-R$35,00-orange)

## 🎯 O Problema Original

Na fábrica, tínhamos uma sirene nova com dois problemas:
1. **Volume insuficiente** - Não alcançava todo o pavilhão
2. **Relógio impreciso** - Atrasava/adiantava constantemente

A solução? Ressuscitar a antiga sirene industrial de 110V que estava no depósito, mas sem seu temporizador original.

## ✨ Funcionalidades

### 🕐 Controle de Horários
- **Até 6 horários programáveis** por dia
- **Configuração por dia da semana** (Dom, Seg, Ter... Qua, Qui, Sex, Sáb)
- **Precisão de segundos** com sincronização NTP automática
- **Ativação/desativação** individual por horário

### 🎮 Controle Manual
- **Botão liga/desliga** via interface web
- **Modo temporizado** (10 segundos) ou **manual direto** (configurável)
- **Acesso remoto** de qualquer dispositivo na rede

### 🌐 Interface Web
- **Design responsivo** - funciona perfeitamente no celular
- **Modo claro/escuro** (tema noturno)
- **Interface intuitiva** - operadores entendem rapidamente
- **Configuração via Wi-Fi** com modo AP inicial

### 🔧 Configuração Flexível
- **Setup Wi-Fi** via portal de configuração
- **Sincronização automática** de horário (NTP)
- **Modo Access Point** para configuração inicial (SSID: `sirene`, Senha: `852456`)
- **Backup de configurações** na EEPROM

## 📋 Hardware Necessário

| Componente | Quantidade | Custo Aproximado |
|------------|------------|------------------|
| ESP8266 (ESP-01s) | 1 | R$ 15,00 |
| Módulo Relé 10A | 1 | R$ 8,00 |
| Fonte 5V 1A | 1 | R$ 12,00 |
| Sirene Industrial 110V | 1 | *Já tinha no depósito* |
| **TOTAL** | - | **R$ 35,00** |

## 🔌 Esquema de Ligação

```
ESP-01s (ESP8266)        Módulo Relé        Sirene 110V
    GPIO0  ------------   IN (Sinal)
    3.3V   ------------   VCC
    GND    ------------   GND
    
    Relé NO ------------  [L] Sirene
    Relé COM -----------  [N] Sirene
                         [~] Sirene --- 110V
```

**Importante:** Este projeto usa o relé em **NO (Normalmente Aberto)**, ou seja:
- `HIGH` no GPIO0 = Relé fechado = Sirene toca
- `LOW` no GPIO0 = Relé aberto = Sirene silenciosa

## 🚀 Instalação e Configuração

### 1. Preparação do Ambiente
```bash
# Instale as bibliotecas necessárias no Arduino IDE:
# - ESP8266 Board Package
# - ArduinoJson by Benoit Blanchon
# - NTPClient by Fabrice Weinberg
```

### 2. Upload do Código
1. Conecte o ESP-01s ao programador USB
2. Selecione a placa: **Generic ESP8266 Module**
3. Configurações recomendadas:
   - Flash Size: **1M (64K SPIFFS)**
   - Upload Speed: **115200**
   - CPU Frequency: **80MHz**
4. Faça o upload do sketch

### 3. Configuração Inicial
1. Conecte-se ao Wi-Fi `sirene` (senha: `852456`)
2. Acesse `http://192.168.4.1`
3. Configure o Wi-Fi da sua rede local
4. O ESP reiniciará e se conectará à sua rede

## 📱 Interface Web

### Páginas Disponíveis
- **`/`** - Página principal com controle e status
- **`/config`** - Configuração do Wi-Fi
- **`/configGeral`** - Configurações do sistema
- **`/horarios`** - Programação dos horários
- **`/status`** - Status em JSON para integração
- **`/toggleModo`** - Alterna entre tema claro/escuro

### Como Programar Horários
1. Acesse `http://[IP-DO-ESP]/horarios`
2. Para cada horário (até 6):
   - Defina hora, minuto e segundo
   - Selecione os dias da semana
   - Marque como ativo/inativo
3. Clique em "Salvar Horários"

## ⚙️ Estrutura do Código

```cpp
// Estrutura principal de configuração
struct ConfigHorarios {
  Horario horarios[MAX_HORARIOS];  // 6 horários
  bool modoNoturno;                // Tema escuro
  bool controleManual;             // Modo liga/desliga
};

// Cada horário tem:
struct Horario {
  int hora, minuto, segundo;
  bool ativo;
  bool dias[7];  // 0=Dom, 1=Seg, ..., 6=Sáb
};
```

## 🔄 Fluxo de Operação

```mermaid
graph TD
    A[Inicialização] --> B[Carrega configurações EEPROM]
    B --> C{Tem Wi-Fi configurado?}
    C -->|Sim| D[Tenta conectar]
    C -->|Não| E[Cria AP 'sirene']
    D --> F{Conectou?}
    F -->|Sim| G[Modo STA]
    F -->|Não| E
    E --> H[Modo AP]
    G --> I[Inicia servidor web]
    H --> I
    I --> J[Sincroniza NTP]
    J --> K[Verifica horários<br/>a cada segundo]
    K --> L{Horário programado?}
    L -->|Sim| M[Ativa sirene]
    L -->|Não| K
```

## 🎨 Personalização

### Modificar Pino do Relé
```cpp
// No início do código, altere:
#define RELE_PIN 0  // GPIO0 padrão
// Para outro pino se necessário
```

### Alterar Credenciais do AP
```cpp
// Na função conectarWiFi(), altere:
WiFi.softAP("sirene", "852456");
// Para:
WiFi.softAP("novo_nome", "nova_senha");
```

### Ajustar Fuso Horário
```cpp
// No NTPClient, altere o offset:
NTPClient(ntpUDP, "pool.ntp.org", -3 * 3600, 60000);
// -3 = GMT-3 (Brasil), ajuste conforme sua região
```

## 🚨 Modos de Operação

### 1. Modo Manual
- Botão liga/desliga diretamente
- Sirene fica ligada até desligar manualmente
- Ideal para testes e uso pontual

### 2. Modo Temporizado
- Botão ativa por 10 segundos automáticos
- Após o tempo, desliga sozinho
- Bom para avisos rápidos

### 3. Modo Automático
- Ativação pelos horários programados
- Considera dias da semana específicos
- Precisão de segundos via NTP

## 📊 Status via JSON

Acesse `http://[IP-DO-ESP]/status` para obter:
```json
{
  "modo": "STA",
  "wifi_ssid": "SuaRedeWiFi",
  "ip": "192.168.1.100",
  "hora": "14:30:45",
  "dia_semana": "Seg",
  "rele": false,
  "modo_noturno": false,
  "controle_manual": true
}
```

## 🛠️ Solução de Problemas

### Problema: AP não aparece
- **Solução:** Reset o ESP desconectando e reconectando a alimentação
- **Alternativa:** Use o código de limpeza de EEPROM primeiro

### Problema: Relé não desliga
- **Verifique:** Se está usando NO (Normalmente Aberto) ao invés de NC
- **Teste:** Inverta a lógica no código se necessário

### Problema: Horário incorreto
- **Verifique:** Conexão com internet para sincronização NTP
- **Ajuste:** Fuso horário na configuração do NTPClient

### Problema: Interface não carrega no celular
- **Verifique:** Se está conectado na mesma rede do ESP
- **Tente:** Limpar cache do navegador

## 📈 Próximas Melhorias

- [ ] Suporte a múltiplas sirenes
- [ ] Integração com Telegram/WhatsApp
- [ ] Log de ativações
- [ ] Modo feriado automático
- [ ] Backup/restore de configuração

## 🤝 Contribuindo

Encontrou um bug? Tem uma ideia para melhorar? 
1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/incrivel`)
3. Commit suas mudanças (`git commit -m 'Add algo incrível'`)
4. Push para a branch (`git push origin feature/incrivel`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## ✨ Curiosidade

Este projeto nasceu como uma forma de **espairecer do desenvolvimento corporativo** e acabou se tornando a solução oficial da fábrica! Às vezes, as melhores soluções surgem quando estamos apenas... brincando com tecnologia. 🎮

---

**Feito com ❤️ e um ESP8266 que insistia em criar AP com nome estranho**

*"Programar hardware é como dar vida ao silício - e ver uma sirene antiga rugir novamente é pura magia!"* 🔧✨
