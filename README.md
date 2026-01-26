# Localiz.ai 

## Projeto ainda em desenvolvimento, sucetivel a mudanças de arquitetura e funcionalidades.

> **Navegação Inteligente Assistida por IA**  
> Encontre pontos de interesse ao longo da sua rota usando comandos de linguagem natural.

##  Sobre o Projeto

O **Waze AI** é um conceito de aplicativo de navegação móvel que integra um agente de Inteligência Artificial para enriquecer a experiência de direção. Diferente dos apps de navegação tradicionais, o Waze AI permite que o usuário interaja via chat para solicitar paradas estratégicas — como "encontrar um posto de gasolina barato no caminho" ou "uma cafeteria relaxante sem desviar muito da rota".

O sistema utiliza um backend em Python (FastAPI) para processamento de linguagem natural (NLU) e cálculo de impacto de desvios, garantindo que as sugestões sejam convenientes e eficientes.

## Funcionalidades Principais

- ** Chat com IA**: Interaja com o app usando linguagem natural para pedir sugestões de paradas.
- ** Busca "Ao Longo da Rota"**: Algoritmo inteligente que encontra pontos de interesse (POIs) próximos à sua rota atual sem causar grandes desvios.
- ** Integração com Mapas**: Visualização clara da rota, paradas sugeridas e impacto no tempo de chegada.
- ** Análise de Impacto**: O sistema avalia o tempo extra e a distância do desvio antes de sugerir uma parada.

##  Stack Tecnológica

### Frontend (Mobile)
- **Framework**: [Flutter](https://flutter.dev/)
- **Mapas**: Google Maps Flutter / Packages de Geolocation
- **Gerenciamento de Estado**: Riverpod / Provider

### Backend (API & AI)
- **Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python)
- **NLU/LLM**: Integração com OpenAI API (GPT) para entendimento de intents.
- **Serviços de Mapa**: Google Maps Platform (Directions, Places, Distance Matrix).

##  Como Executar (Em Desenvolvimento)

### Pré-requisitos
- Flutter SDK instalado.
- Python 3.9+ instalado.
- Chave de API do Google Maps e OpenAI.

### Configuração do Backend
1. Navegue até a pasta de serviços:
   ```bash
   cd apps/services/api
   ```
2. Instale as dependências (recomendado usar ambiente virtual):
   ```bash
   pip install -r requirements.txt
   # Se o arquivo não existir, instale manualmente: fastapi uvicorn httpx pydantic python-dotenv googlemaps
   ```
3. Configure as variáveis de ambiente (`.env`):
   ```env
   GOOGLE_MAPS_API_KEY=sua_chave_aqui
   OPENAI_API_KEY=sua_chave_aqui
   ```
4. Execute o servidor:
   ```bash
   uvicorn app.main:app --reload
   ```

### Configuração do Mobile
1. Navegue até o app Flutter:
   ```bash
   cd apps/app
   ```
2. Instale as dependências:
   ```bash
   flutter pub get
   ```
3. Execute no emulador ou dispositivo físico:
   ```bash
   flutter run
   ```

## Estrutura do Repositório

```
waze_ai/
├── apps/
│   ├── app/            # Código fonte do App Flutter
│   └── services/       
│       └── api/        # Backend FastAPI e Lógica de IA
├── docs/               # Documentação detalhada do projeto
└── ...
```

## Roadmap

- [ ] Implementação do esqueleto FastAPI.
- [ ] Integração básica com Google Maps no Flutter.
- [ ] Desenvolvimento do NLU para entender comandos de parada.
- [ ] Algoritmo de busca de POIs ao longo da polilinha.
