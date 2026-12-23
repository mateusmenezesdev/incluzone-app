<p align="right">
  <a href="./README.md">🇺🇸 Read in English</a> | <strong>🇧🇷 Português</strong>
</p>

# IncluZone — Aplicativo Mobile

> **Acessibilidade mais perto de todos.**

[![Site Oficial](https://img.shields.io/badge/Site_Oficial-064579?style=for-the-badge&logo=vercel&logoColor=white)](https://incluzone.vercel.app/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/incluzone.tcc/)
[![Repositório Web](https://img.shields.io/badge/Repositório_Web-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mateusmenezesdev/incluzone-web)

O **IncluZone** é um aplicativo mobile desenvolvido como Trabalho de Conclusão de Curso (TCC) do curso Técnico em Desenvolvimento de Sistemas pela **Etec**. A plataforma utiliza tecnologia colaborativa e inteligência artificial para mapear, localizar e monitorar vagas de estacionamento acessíveis, promovendo autonomia e segurança na mobilidade urbana.

---

## 📱 Demonstração

<p align="center">
  <img src="./docs/demo.webp" alt="Demonstração do aplicativo IncluZone" width="300" />
</p>

---

## 🎯 Problema e Propósito

Encontrar vagas reservadas disponíveis, lidar com o uso indevido desses espaços e a falta de monitoramento eficiente dificultam a rotina de pessoas que dependem de acessibilidade. O IncluZone centraliza essas informações em um mapa interativo voltado para vagas destinadas a:

- **PcD** (Pessoas com Deficiência)
- **Idosos**
- **Gestantes**
- **TEA** (Transtorno do Espectro Autista)

---

## ✨ Funcionalidades Principais

- **Mapa Interativo com Filtros:** Visualização de vagas cadastradas via OpenStreetMap com filtros por categoria, exibindo localização, endereço e foto do local.
- **Modo Offline Inteligente:** Detecção de conectividade Wi-Fi que carrega o mapa offline por meio de cache quando necessário.
- **Pré-registro de Vagas com Validação por IA:** Usuários podem enviar localização, tipo de vaga e fotografia; a **IA Gemini** analisa a imagem para validar se a vaga realmente existe antes de exibi-la no mapa.
- **Registro de Uso Indevido:** Possibilidade de reportar situações irregulares em vagas reservadas.
- **Autenticação e Histórico:** Login seguro com Google OAuth (via Supabase) e tela de histórico para consultar e gerenciar os registros realizados.
- **Acessibilidade na Interface:** Controles dedicados para aumentar e diminuir o tamanho da fonte, alto contraste, ícones de fácil identificação e fluxo direto com menu lateral.

---

## 🛠️ Tecnologias Utilizadas

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

- **Front-end Mobile:** Flutter e Dart (foco em Android)
- **Back-end & Banco de Dados:** Supabase (PostgreSQL) e autenticação Google OAuth
- **Mapas & Geolocalização:** OpenStreetMap com suporte a cache offline
- **Inteligência Artificial:** API do Google Gemini para validação de imagens

---

## 🌍 Impacto Social e Legislação

O projeto está alinhado à **Agenda 2030 da ONU** e à legislação brasileira de acessibilidade:

- **ODS 10 (Redução das Desigualdades):** Promove inclusão e autonomia para pessoas com dificuldades de mobilidade.
- **ODS 11 (Cidades e Comunidades Sustentáveis):** Contribui para espaços urbanos mais acessíveis e inclusivos.
- **Lei nº 10.098/2000 e Decreto nº 5.296/2004:** Ao mapear locais com vagas acessíveis, o aplicativo incentiva o cumprimento das normas legais e conscientiza a população sobre direitos de acessibilidade.

---

## 📁 Estrutura do Projeto

```text
├── android/               # Configurações nativas Android
├── assets/                # Imagens, ícones e recursos estáticos
├── docs/                  # Documentação e mídia do projeto
├── lib/                   # Código-fonte principal em Dart/Flutter
├── analysis_options.yaml  # Regras de lint e boas práticas
└── pubspec.yaml           # Dependências e metadados do app
```

---

## 🚀 Como Executar Localmente

1. Certifique-se de ter o [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.
2. Clone o repositório:
   ```bash
   git clone [https://github.com/mateusmenezesdev/incluzone-app.git](https://github.com/mateusmenezesdev/incluzone-app.git)
   cd incluzone-app
   ```
3. Instale as dependências:
   ```bash
   flutter pub get
   ```
4. Configure as credenciais necessárias (Supabase e API do Gemini) e execute o aplicativo:
   ```bash
   flutter run
   ```

---

## 🔗 Links do Projeto

- 🌐 **Site de divulgação e download do APK:** [incluzone.vercel.app](https://incluzone.vercel.app/)
- 💻 **Repositório do site:** [mateusmenezesdev/incluzone-web](https://github.com/mateusmenezesdev/incluzone-web)
- 📸 **Instagram:** [@incluzone.tcc](https://www.instagram.com/incluzone.tcc/)
