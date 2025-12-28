# Guardian Tracker 🛰️

![Status](https://img.shields.io/badge/Status-Em_Produção-success?style=for-the-badge) ![Complexity](https://img.shields.io/badge/Complexidade-High-red?style=for-the-badge) ![Tech](https://img.shields.io/badge/Tech-Flutter_|_WebSockets-blue?style=for-the-badge)

> **Nota:** Este repositório é um **estudo de caso** de um software proprietário desenvolvido por mim. Ele serve como demonstração de portfólio técnico e **não contém o código-fonte original completo**.

---

## 📱 Sobre o Projeto

O **Guardian Tracker** é uma plataforma abrangente de segurança e gestão de ativos móveis. Ele unifica em um único aplicativo ("Super App") módulos de **Rastreamento em Tempo Real**, **Gestão Financeira**, **Vistorias Veiculares** e um **CRM de Vendas**.

Projetado para atender desde donos de veículos individuais até gestores de grandes frotas, o app processa milhares de eventos de telemetria por minuto, exigindo uma engenharia focada em performance e eficiência de bateria.

## 🏛️ Arquitetura e Engenharia de Software

**Planejei do zero toda a arquitetura do app.** O projeto segue estritamente a **Clean Architecture** combinada com **Domain-Driven Design (DDD)**, garantindo desacoplamento e testabilidade.
* **Estrutura:** Modularização por *features* (Reporting, Monitoring, Vehicle, CRM).
* **Camadas:** `Domain` (Regras de Negócio/Entidades), `Data` (Repositórios/DTOs), `Presentation` (Bloc/Cubit), `DI` (Injeção de Dependências).

## 🚀 Desafios Técnicos & Soluções Avançadas

### 1. Mapa de Alta Performance com Milhares de Pontos 🗺️
O maior gargalo de apps de rastreamento é renderizar frotas grandes sem travar a UI (Jank).
* **Solução:** Implementação customizada sobre o `flutter_map`.
* **Clustering:** Agrupamento dinâmico de marcadores para reduzir o custo de renderização.
* **Isolates (Multithreading):** O parsing de grandes listas de posições (`JSON parsing`) e a lógica de remoção de duplicatas são executados em **Isolates** (via `compute`), liberando a Thread Principal para manter as animações a 60fps.

### 2. Comunicação Real-Time Híbrida (WebSockets + Polling Adaptativo) ⚡
Para garantir a atualização da posição dos veículos em tempo real:
* **WebSockets (Reverb/Pusher):** **Criei do zero o algoritmo de conexão com o Reverb focado em performance e segurança.** Implementação de um serviço robusto de socket com reconexão automática e autenticação de canais privados.
* **Polling Adaptativo:** Para listas estáticas, criei um algoritmo de polling inteligente (`adaptive interval`) que ajusta a frequência de requisições baseada no número de itens carregados, economizando bateria e banda do usuário.

### 3. Gestão de Estado e Paginação Infinita 🔄
Utilização do padrão **"Controller inside Cubit"**.
* O `Cubit` gerencia o ciclo de vida do `PagingController` (da lib `infinite_scroll_pagination`), permitindo atualizações silenciosas da lista (sem *flicker*) quando novos dados chegam via Polling ou Socket, mantendo a posição de scroll do usuário intacta.

### 4. Otimização de Imagens e Vistoria 📷
Módulo de vistoria com compressão inteligente de imagens no device antes do upload, garantindo envio rápido mesmo em áreas com cobertura 3G instável.

## 🛠️ Tech Stack

* **Linguagem:** Dart
* **Framework:** Flutter
* **Gerência de Estado:** Bloc & Cubit
* **Mapas:** flutter_map (Custom Tile Providers: Satellite, Dark, Light)
* **Real-time:** WebSockets (Protocolo Pusher/Reverb)
* **Backend Services:** Firebase (Remote Config, Push Notifications, Analytics)
* **CI/CD:** Pipeline automatizado usando **Codemagic** para deploy nas lojas.
