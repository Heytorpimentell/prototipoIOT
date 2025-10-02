# Dashboard IoT — ESP32

Este projeto é um **painel web em HTML estático** para visualizar em tempo real os dados enviados por um ESP32 (ou dispositivo IoT similar). Ele foi pensado para monitorar **temperatura, umidade e luminosidade**, mas pode ser facilmente adaptado a outros sensores.

---

## 📌 Funcionalidades

- Visualização em **cards** dos últimos valores lidos de:
  - 🌡️ Temperatura
  - 💧 Umidade
  - 💡 Luminosidade
- Atualização **automática** dos dados em intervalos configuráveis (1s, 2s, 5s, 10s).
- Gráfico de linha (usando **Chart.js**) com até **60 últimas leituras**.
- Área de **logs** mostrando cada atualização recebida.
- Indicação de **status da conexão** (conectado, desconectado, erro).
- Botão para configurar o **IP do ESP32** em tempo de execução.
- Exportação das leituras para **CSV** (pressionando a tecla `E`).

---

## 🚀 Como usar

1. **Obtenha o IP do seu ESP32**
   - Após carregar o firmware no ESP32, ele exibirá no serial monitor ou display (caso configurado) o endereço IP.
   - Exemplo: `http://192.168.0.123`

2. **Configure o endpoint no dashboard**
   - Existem duas formas:
     - **Definindo direto no código:**
       - Abra o arquivo `dashboard.html` e edite a linha:
         ```js
         let ESP32_IP = 'http://192.168.0.123'
         ```
     - **Ou pelo navegador:**
       - Abra o `dashboard.html` no seu navegador.
       - No campo de texto no canto superior direito, digite o IP do ESP32.
       - Clique em **Definir IP**.

3. **Verifique o formato da resposta do ESP32**
   - O endpoint esperado é: `http://SEU_IP/data`
   - Deve retornar JSON:
     ```json
     {
       "temperature": 25.3,
       "humidity": 60.1,
       "luminosity": 2300
     }
     ```
   - Também funciona com chaves alternativas:
     - `temp` em vez de `temperature`
     - `hum` em vez de `humidity`
     - `lux` ou `ldr` em vez de `luminosity`

4. **Interaja com o painel**
   - Os valores mais recentes aparecem nos **cards**.
   - O **gráfico** é atualizado continuamente com as últimas leituras.
   - A área de **logs** registra cada atualização, erros e mudanças de IP.
   - O status de conexão indica se o ESP32 está respondendo corretamente.

5. **Exportar dados**
   - Pressione a tecla `E` no teclado.
   - Será baixado um arquivo `readings.csv` com todas as leituras armazenadas.

---

## ⚙️ Estrutura do arquivo

- `dashboard.html` → Arquivo único contendo **HTML, CSS e JS**.
- Não depende de backend: funciona **localmente** no navegador.
- Usa **Chart.js** via CDN para os gráficos.

---

## 📂 Personalização

- **Sensores adicionais:** basta adicionar novos cards e datasets no código JavaScript.
- **Estilo:** o CSS já vem com tema escuro, mas pode ser alterado facilmente nas variáveis `:root`.
- **Intervalo padrão:** está definido para 2 segundos. Pode ser alterado em:
  ```js
  let pollInterval = 2000
  ```
- **Quantidade de pontos no gráfico:** padrão = 60. Alterar em:
  ```js
  const maxPoints = 60
  ```

---

## 🛠️ Requisitos

- Navegador moderno (Chrome, Edge, Firefox, etc.)
- ESP32 configurado para responder em `http://SEU_IP/data` com JSON válido

---

## 📖 Resumo

O **Dashboard IoT ESP32** é uma solução rápida e prática para visualizar dados de sensores em tempo real sem precisar de backend ou frameworks complexos. Basta abrir o `dashboard.html` no navegador, configurar o IP do dispositivo e acompanhar as leituras.

👉 Use este painel como base para projetos acadêmicos, POCs ou protótipos de IoT.