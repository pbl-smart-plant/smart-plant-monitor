# PlantCare — Relatório intermédio

## 1. Identificação

* **Universidade:** Universidade Europeia
* **Faculdade:** IADE - Faculdade de Design, Tecnologia e Comunicação
* **Curso:** Engenharia Informática - EaD 2026/2027
* **Unidades Curriculares:** 
  * Sistemas Distribuídos
  * Computação Física e IoT
  * Engenharia de Software
  * Inteligência Artificial

* **Nome do Projeto:** PlantCare - Monitor de bem estar para plantas
* **Grupo:** 05
* **Elementos do Grupo:**
  * Daniel Cruz (20240455) 
  * Rui Encarnação (20240458) 
  * Dylane Esteves(20240914)  
  * Rute Frutuoso (20241693)

* **Link para o Repositório GitHub:** https://github.com/pbl-smart-plant/smart-plant-monitor
* **Palavras-chave:** IoT, ESP32, Monitorização de Plantas, Sensores, API REST, MySQL, Modelo Preditivo, Casas Inteligentes

---

## 2. Descrição e Contextualização

### 2.1. Descrição do Projeto e Problema a Resolver
Ter um pequeno jardim em casa pode ajudar a equilibrar o bem-estar que, cada vez mais, pessoas procuram no seu lar. No entanto, o ritmo acelerado do dia-a-dia deixa qualquer um com os horários trocados e não é difícil perder a noção de: "foi neste fim de semana que reguei as plantas?" quando na realidade já foi há três semanas.
Pretendemos, com este projeto, ajudar todos os PlantLovers a estarem mais atentos às necessidades das suas plantas, mesmo que o seu dia-a-dia seja num ritmo mais acelerado do que aquilo que eles gostariam.

### 2.2. Motivação e Objetivos
* **Motivação:** Tendo vários PlantLovers na constituição do grupo, foi fácil chegar à ideia deste projeto, pois tem sido um dos desafios ao longo do curso: manter todas as plantas de casa vivas.
* **Objetivos:** 
  * Objetivo 1: Criar protótipo IoT baseado em ESP32 para recolha de dados. - **CUMPRIDO**
  * Objetivo 2: Implementar servidor web e base de dados relacional. - **CUMPRIDO**
  * Objetivo 3: Desenvolver modelo preditivo de IA para sugerir um melhor cuidado de determinada planta. - **Milestone 3**

### 2.3. Público-Alvo
Amantes de plantas, com vidas activas e agitadas.

### 2.4. Fases do Projeto
Seguindo a sugestão do docente de Sistemas Distribuídos, o projeto será desenvolvido em duas fases:

**Fase 1 – Monitorização e alertas - implementado parcialmente**
- Leitura da humidade do solo, humidade e temperatura do ar e luminosidade(o sensor adquirido não satisfaz as necessidades, novo sensor a ser implementado até à entrega final).
- Envio periódico dos dados para o servidor via REST e armazenamento em MySQL.
- Alertas ao utilizador quando a planta precisa de atenção (ex.: solo demasiado seco) - visível atualmente no Grafana.
- Recolha contínua de dados nas 4 casas.

**Fase 2 – Atuação automática (até à entrega final, 01-02-2027)**
- Rega automática através de uma mini bomba de água controlada por relé.
- Reservatório de água com sensor de nível e alerta quando a água estiver a acabar.
- Sugestões de cuidados geradas pelo modelo de IA, com base nos dados recolhidos e na previsão meteorológica.

### 2.5. Enquadramento nas Unidades Curriculares
* **Sistemas Distribuídos:** Gestão de projeto, infraestrutura de comunicação e integração dos serviços.
* **Computação Física e IoT:** Programação do ESP32, leitura de sensores e envio de dados via REST.
* **Inteligência Artificial:** Tratamento de dados de sensores e fontes externas para treino de modelos de preditivos de cuidados.
* **Engenharia de Software:** Especificação de requisitos funcionais e não funcionais e definição dos guiões de teste.

---

## 3. Requisitos e Especificações Técnicas Implementadas

### 3.1. Requisitos Técnicos e Tecnologias
* **Hardware:** Microcontrolador ESP32, sensor capacitivo de humidade do solo, sensor de temperatura e humidade do ar (DHT11), sensor de luminosidade (BH1750 - no kit veio outro sensor, que não cumpre com o pretendido, uma vez que só identifica se há luz ou não), breadboard (substituída por  e cabos. Na Fase 2: mini bomba de água 5V, módulo relé e sensor de nível de água.
* **Software & Linguagens:** C/C++ (PlatformIO no CLion), Python (na API e futuramente no Treino de IA), SQL (MySQL), API em FastAPI (Servidor Web REST).
* **Plataformas & Ferramentas:** GitHub, Grafana, AWS, IntelliJ IDEA, CLion, Docker, MySQL.
  
### 3.2. Lista de Material

| Componente | Quantidade (por elemento) | Descrição / Função | Fase |
|---|---|---|---|
| ESP32 DevKit V1 | 1 | Microcontrolador principal com Wi-Fi | 1 |
| Sensor capacitivo de humidade do solo | 1 | Medição da humidade do solo | 1 |
| Sensor de temperatura e humidade do ar (DHT11) | 1 | Medição da temperatura e humidade do ar | 1 |
| Breadboard e cabos jumper | 1 conjunto | Montagem do circuito | 1 |
| Powerbank / fonte 5V | 1 | Alimentação do sistema | 1 |
| Sensor de nível de água (HW038) | 1 | Alerta de reservatório vazio | 1 |
| Sensor de luminosidade (BH1750 - a implementar) | 1 | Medição da luz | 2 |
| Mini bomba de água submersível 5V + tubo | 1 | Rega automática | 2 |
| Módulo relé 5V | 1 | Ligar e desligar a bomba | 2 |
| Sensor de Proximidade | 1 | Para ativação da tela | 2 |


### 3.3. Guiões de Teste Preliminares
* **Guião de Teste 1: Registo e Envio de Dados do Sensor**
  1. O utilizador liga o vaso ao powerbank
  2. Na primeira utilização, liga o telemóvel à rede **PlantCare - Setup** ( utiliza a biblioteca Wi-Fi Manager) para configurar o wi-fi no ESP32.
  3. O ESP32 lê os valores dos sensores e mostra os valores no OLED.
  4. A cada 5 minutos, o ESP32, envia a leitura via POST/api/leituras identificado pela sua chave (X-API-KEY).
  5. A API valida os dados e guarda-os na tabela de leituras.
  6. *Resultado Esperado:* A leitura aparece na DB com a data e hora UTC e na dashboard em menos de 10 segundos (RNF02).

* **Guião de Teste 2: Pedido recusado**
  1. Envia uma leitura com a chave errada ou com a percentagem do solo a 150%.
  2. *Resultado Esperado:* A API responde: 401 ou 400. - nada é guardado.
 
---

## 4. Arquitetura e Design da Solução Implementadas à data

### 4.1. Arquitetura Computacional 

<img width="772" height="562" alt="image" src="https://github.com/user-attachments/assets/99d1ed72-dff6-4a6d-8ba3-02a11f858026" />

*Diagrama de blocos (imagem gerada por IA). Notas sobre a arquitetura atual:*

- ESP32: o sistema tem **4 dispositivos**, um em casa de cada elemento do grupo, todos a enviar dados para o mesmo servidor online - AWS EC2 Docker Compose.
- Utilizador: consulta os dados e os avisos através do **dashboard web**, que comunica com a API REST.*

- o API REST é o único ponto de escrita na BD: autentica cada vaso, valida os dados e recolhe a metereologia.
- o MySQL guarda os utilizadores, vasos, espécies, plantas, leituras e metereologia.
- o Grafana gere o login dos utilizadores e *dashboards*.
- o OpenMeteo é fonte de dados externa.
  
---

### 4.2. Esboço do Artefacto Físico

<img width="310" height="440" alt="image" src="https://github.com/user-attachments/assets/f2c15525-66eb-4dca-855a-d935ddb62c00" />
<img width="310" height="440" alt="image" src="https://github.com/user-attachments/assets/f79dea72-dc67-42d0-aa39-e2ac225152c7" />

<img width="310" height="440" alt="image" src="https://github.com/user-attachments/assets/9d451afc-63a9-46cb-8a82-67c791a418bb" />
<img width="310" height="440" alt="image" src="https://github.com/user-attachments/assets/598a6949-15da-4532-ba89-6417245c74fd" />


- **Fase 2**: a base do vaso funcionará como **reservatório de água**, com mini bomba controlada pelo relé e sensor de nível para alertar quando a água estiver a acabar.

---

## 4.3. Base de Dados

<img width="2402" height="3640" alt="plantcare" src="https://github.com/user-attachments/assets/12f2cc4a-10d0-4926-a2a0-4eb6cf5cc497" />

As 11 tabelas do modelo ER foram criadas logo de início, para que as fases seguintes não obriguem a mudar o esquema.
Nesta fase são usadas utilizadores, dispositivos, especies, plantas, leituras e meteo. As restantes já estão criadas para a fase seguinte.

## 4.4. Segurança

- Cada vaso tem uma chave própria, enviada no cabeçalho X-API-Key e guardada como hash. Nem o admin consegue ver a chave de um vaso depois de a criar;
- Palavras-passe dos utilizadores guardadas pelo Grafana com hash e sal;
- Wi-Fi configurado pelo telemóvel; secrets.h e .env fora do Git;
- Porta do MySQL fechada à internet (só acessível na própria máquina ou por túnel SSH);
- Grafana com um utilizador da BD só de leitura.

## 4.5. Plataforma Modular

Cada peça comunica com as outras através de uma interface bem definida, por isso pode ser trocada ou escalada sem mexer nas restantes:

**Novo vaso:** basta o admin gerar uma chave. O mesmo firmware serve todos, e o código do vaso é gerado a partir do ID do chip.
**Novo sensor:** um campo opcional na leitura (como já acontece com a luz e o nível de água).
**Nova interface:** uma app própria pode substituir o Grafana a ler a mesma BD e a usar a mesma API.
**Escala:** a API não guarda estado, por isso pode correr em vários contentores atrás de um balanceador de carga.

## 5. Hardware e Firmware

## 5.1. Tabela de Circuitos

| Componente | Pino do Componente | ESP32 | Notas |
|---|---|---|---|
| Sensor de solo (capacitivo) | AOUT	| GPIO 34	| ADC1: funciona com o Wi-Fi ligado |
|  | VCC / GND | 3V3 / GND |   |
| HW-038 (nível de água)	| S	| GPIO 35	| ADC1 |
|   | +	| GPIO 25	| Alimentado só durante a leitura (menos corrosão) |
|   | −	| GND |   |
| DHT11	| DATA	| GPIO 5 |   |
|   | VCC / GND	| 3V3 / GND	|   |
| OLED SSD1306	| SDA / SCL	| GPIO 21 / 22	| I2C |
| Módulo relé	| IN	| GPIO 23 | Ainda não funcional, uma vez que reinicia o ESP32 - a corrigir |
|   | VCC / GND	| VIN (5 V) / GND |   |
| Bomba	| + / −	| NO do relé / GND da fonte da bomba	| Ainda não funcional, uma vez que reinicia o ESP32 - a corrigir |
| Botão BOOT	| —	| GPIO 0 |	5 s carregado → apaga o Wi-Fi guardado |

## 5.2. Organização do Firmware

O firmware está em firmware/plantcare/, dividido em módulos com responsabilidades separadas:

| Ficheiro | Responsabilidade |
|---|---|
| plantcare.ino	| Ciclo principal, sem delay(): cada tarefa corre no seu intervalo (millis()) |
| config.h	| Pinos, calibração e regras comuns às 4 réplicas |
| sensores.*	| Leituras (média de 10 amostras nos sensores analógicos) |
| rega.*	| Máquina de estados da bomba |
| ecra.*	| Ecrãs do OLED |
| rede.*	| Wi-Fi (WiFiManager), relógio (NTP) e código do vaso |
| api.*	| Envio das leituras para a API |
| secrets.h	| Endereço da API e chave do vaso (fora do Git) |

## 6. Dificuldades e Soluções

| Dificuldade	| Causa	| Solução |
|---|---|---|
| O ESP32 reiniciava sempre que a bomba ligava (POWERON_RESET, Guru Meditation Error)	| A bomba partilhava a alimentação do ESP32: ao arrancar, a corrente faz cair a tensão (brownout) e o motor gera ruído	| Bomba adiada para o M3. Solução planeada: fonte separada com GND comum |
|Bomba ligada com o firmware a dizer "PARADA"	| Relés active-LOW / active-HIGH diferentes entre réplicas	| Regra do grupo: bomba sempre em COM + NO; nível lógico do relé configurável no config.h |
|Escolha dos pinos analógicos	| O ADC2 e o ADC4 do ESP32 deixam de funcionar com o Wi-Fi ativo	| Sensores analógicos em pinos do ADC1 (GPIO 34 e 35) |
|Passwords de Wi-Fi diferentes em cada casa	| Não podem ir para o repositório público	| Configuração pelo telemóvel com o WiFiManager |

## 7. Estrutura do Repositório

| Pasta | Conteúdo |
|---|---|
| Documentacao/	| Relatórios de cada entrega |
| firmware/plantcare/	| Código do ESP32 (PlatformIO, para o CLion) |
| platformio.ini	| Configuração do PlatformIO (na raiz, para o CLion) |
| servidor/api/	| API REST (FastAPI) e script do admin para criar vasos |
| servidor/mysql/	| Esquema da BD, utilizadores, espécies iniciais e dados de teste (só local) |
| servidor/grafana/	| Ligação automática do Grafana ao MySQL |
| servidor/backup/	| Cópia de segurança diária da BD |
| servidor/docker-compose.yml	| Arranca MySQL, API e Grafana com um comando |

## 8. Planeamento até à Entrega Final
 
### 8.1. Distribuição de Tarefas
 
A Distribuição de tarefas acontece de forma fluída, uma vez que todos os elementos vão contribuindo ativamente de acordo com a sua disponibilidade, ou, pelo menos, sugerindo melhorias.
 
Todos os elementos do grupo têm uma réplica do sistema em casa e participam nas apresentações.
 
<img width="1549" height="625" alt="Image" src="https://github.com/user-attachments/assets/6ce96885-4e43-4569-a145-9f2fff28b756" />

 
