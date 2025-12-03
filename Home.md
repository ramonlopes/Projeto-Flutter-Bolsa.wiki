# Projeto Flutter Bolsa

Bem-vindo ao wiki do Projeto Flutter Bolsa — uma aplicação Flutter para gerenciar e visualizar cotações, notícias e carteira de ações/ativos. Esta página serve como ponto de partida para desenvolvedores e colaboradores: contém visão geral, como rodar localmente, arquitetura, práticas recomendadas e guia de contribuição.

---

## Índice
- [Visão Geral](#visão-geral)
- [Principais Funcionalidades](#principais-funcionalidades)
- [Screenshots](#screenshots)
- [Requisitos](#requisitos)
- [Instalação e Execução Rápida](#instalação-e-execução-rápida)
- [Configuração (API / Variáveis de Ambiente)](#configuração-api--variáveis-de-ambiente)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Arquitetura e Fluxo de Dados](#arquitetura-e-fluxo-de-dados)
- [Testes](#testes)
- [CI / CD](#ci--cd)
- [Melhores Práticas](#melhores-práticas)
- [Como Contribuir](#como-contribuir)
- [Resolução de Problemas](#resolução-de-problemas)
- [Licença e Contato](#licença-e-contato)

---

## Visão Geral
O Projeto Flutter Bolsa tem como objetivo fornecer uma interface móvel responsiva para visualização de cotações em tempo real, gerenciamento de carteira (compra/venda virtual), gráficos simples e feed de notícias financeiras. Pode ser usado como base para integrações com APIs de mercado, backends próprios, ou como app educacional.

## Principais Funcionalidades
- Visualização de cotações em tempo real (ou atualizações periódicas).
- Páginas de detalhe para cada ativo (gráficos, indicadores, notícias).
- Gestão de carteira virtual: adicionar, editar, excluir posições.
- Notificações e alertas (limiares de preço).
- Favoritos e busca por símbolo/nome.
- Modo claro/escuro e suporte a diferentes tamanhos de tela.

## Screenshots
Insira aqui imagens do app (coloque os arquivos no repositório ou no wiki e aponte as URLs):
- Tela inicial / Lista de ativos
- Detalhe do ativo com gráfico
- Carteira / Posições
- Configurações

Exemplo de markdown para imagem:
```markdown
![Lista de ativos](assets/docs/screenshots/lista_ativos.png)
```

## Requisitos
- Flutter SDK >= 3.x (ou versão usada no projeto)  
- Dart >= 2.17 (ajuste conforme o projeto)
- Android SDK / Xcode para builds nativos (se necessário)
- Conexão com API de mercado (ou modo mock para desenvolvimento)

## Instalação e Execução Rápida

1. Clone o repositório:
```bash
git clone https://github.com/ramonlopes/Projeto-Flutter-Bolsa.git
cd Projeto-Flutter-Bolsa
```

2. Instale dependências:
```bash
flutter pub get
```

3. Configure variáveis de ambiente (veja seção abaixo).

4. Rode em modo debug:
```bash
flutter run
```

5. Para builds de release:
```bash
flutter build apk --release
# ou
flutter build ios --release
```

## Configuração (API / Variáveis de Ambiente)
Este projeto espera chaves/URLs de API para buscar cotações e notícias. Sugestão de arquivo de configuração (não comitar chaves sensíveis):
- `.env` (usado no ambiente de desenvolvimento)
Exemplo:
```env
API_BASE_URL=https://api.exemplo.com
API_KEY=your_api_key_here
ENABLE_MOCK=false
```
No código, use uma classe de configuração ou pacote como flutter_dotenv:
```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

final baseUrl = dotenv.env['API_BASE_URL'];
```

## Estrutura do Projeto
Estrutura sugerida (ajuste conforme seu repositório):
```
lib/
├─ main.dart
├─ src/
│  ├─ app.dart
│  ├─ modules/
│  │  ├─ home/
│  │  ├─ asset_detail/
│  │  ├─ portfolio/
│  │  └─ settings/
│  ├─ core/
│  │  ├─ models/
│  │  ├─ services/
│  │  ├─ repositories/
│  │  └─ utils/
│  └─ shared/
│     ├─ widgets/
│     └─ themes/
assets/
  ├─ images/
  └─ docs/screenshots/
test/
  ├─ unit/
  └─ widget/
```

## Arquitetura e Fluxo de Dados
Recomendado:
- Camadas: Presentation (Widgets/State), Domain (use cases, models) e Data (API/repository).
- Gerenciamento de estado: Provider / Riverpod / Bloc — escolha consistente em todo o projeto.
- Repositório: encapsula chamadas HTTP, mapeia DTOs para modelos.
- Cache local: Hive / SharedPreferences para dados offline e configuração.

Exemplo simples de fluxo:
- UI -> ViewModel/Controller -> Repository -> DataSource (API) -> DTO -> Model -> UI

## Testes
- Testes unitários para lógica de negócio (pasta test/unit).
- Testes de widget para componentes importantes (pasta test/widget).
- Exemplo de comando:
```bash
flutter test
```

## CI / CD
Sugestão de workflow GitHub Actions:
- Run on push to main/PR: flutter analyze, flutter test, build (opcional).
- Deploy automático para Firebase App Distribution ou Play Store (configurar secrets).

Um exemplo básico de job:
```yaml
name: Flutter CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.7.0'
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test --coverage
```

## Melhores Práticas
- Não comitar chaves/segredos. Use secrets em CI e .env local ignorado por .gitignore.
- Documentar decisões arquiteturais no wiki.
- Manter PRs pequenos e focados.
- Escrever testes básicos para novas features.

## Como Contribuir
1. Fork e branch: crie uma branch com o prefixo feature/ ou fix/.
2. Abra PR com descrição clara e link para issue (se houver).
3. Executar linters, analisar e garantir testes.
4. Mantenha commits pequenos e com mensagens claras.

Template mínimo de PR:
- Título: [feature|fix] Breve descrição
- Descrição: O que foi feito, por que, como testar, screenshots se aplicável.
- Checklist:
  - [ ] Testes adicionados/atualizados
  - [ ] Documentação atualizada
  - [ ] Lint passando

## Resolução de Problemas
- Erro "Missing SDK" -> verificar PATH do Flutter.
- Dependência quebrada -> rodar `flutter pub cache repair`.
- Problemas de build Android -> garantir versão do SDK e minSdkVersion compatível.

## Licença e Contato
- Licença: Escolha uma licença (MIT, Apache-2.0, etc.) e coloque no repositório.
- Contato: ramonlopes (GitHub) — abra issues para bugs e solicitações de feature.

---

Se quiser, eu adapto esse conteúdo com:
- Textos e imagens reais (forneça screenshots).
- Um template para a página "Configuração" separada com variáveis e exemplos de integração.
- Um arquivo CONTRIBUTING.md e um modelo de ISSUE/PR que eu posso criar para você.
