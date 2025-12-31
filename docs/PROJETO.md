# Waze AI — Documentação do Projeto

## 1. Visão geral
Aplicativo móvel de navegação (Flutter) com um agente de IA que entende comandos em linguagem natural via chat e sugere pontos de interesse (ex.: estações, postos) "ao longo da rota" sem causar desvios significativos. Backend em Python (FastAPI) fornece NLU, cálculo de rotas e buscas em APIs de mapa.

## 2. Fluxo do usuário
- Usuário define Origem e Destino (opcional: paradas intermediárias).
- Usuário escreve no chat (ex.: "Vou encontrar meu amigo na estação mais próxima entre Estação Belém e Estação Paraná").
- Backend/NLU converte texto em JSON de intent.
- Se intent indicar busca ao longo da rota, backend: calcula rota, amostra pontos, busca Places Nearby, calcula impacto (desvio/tempo) e retorna sugestão.
- App mostra sugestão no chat com opção [Aceitar] / [Recusar].
- Ao aceitar, waypoint é adicionado e rota é recomputada.

## 3. Objetivos do projeto (TCC-friendly)
- Demonstrar integração LLM/NLU + APIs de mapas.
- Implementar algoritmo para buscar POIs próximos à polilinha da rota.
- UX simples: mapa + chat, confirmação do usuário antes de alterar rota.

## 4. Stack tecnológica
- Frontend: Flutter
  - Pacotes sugeridos: `google_maps_flutter`, `flutter_polyline_points`, `geolocator`, `dio` ou `http`, `riverpod`/`provider`.
- Backend: Python + FastAPI
  - Pacotes sugeridos: `fastapi`, `uvicorn`, `httpx`, `pydantic`, `python-dotenv`.
- APIs de mapa: Google Maps (Directions, Places, Distance Matrix) ou alternativas OSM/OpenRouteService.
- NLU/LLM: OpenAI API (GPT) inicialmente, com fallback baseado em regras/regex para protótipo.

## 5. Endpoints sugeridos (FastAPI)
- POST `/nlu/parse`
  - Body: `{ "text": "..." }`
  - Response: intent JSON (ver seção 6).
- POST `/route/compute`
  - Body: `{ "origin": [lat,lon], "destination": [lat,lon], "waypoints": [[lat,lon], ...] }`
  - Response: rota (polilinha, steps, duration, distance).
- POST `/route/find_along`
  - Body: `{ "polyline": "...", "place_type": "train_station", "sample_km": 1 }`
  - Response: lista de candidatos com métricas (`added_time_s`, `lateral_m`, `place_id`, `name`).
- POST `/route/add_waypoint`
  - Body: `{ "route_id": "...", "waypoint": [lat,lon] }`
  - Response: rota atualizada.

## 6. Formato de intent (exemplo)
Exemplo de saída normalizada da NLU:

{
  "intent": "find_place_along_route",
  "place_type": "train_station",
  "between_waypoints": ["Estação Belém", "Estação Paraná"],
  "confirmation_required": true
}

Outros intents possíveis: `add_stop`, `change_route_preference`, `find_meeting_point`, `ask_info`.

### Observação
No protótipo, o NLU pode retornar sempre esse JSON para intents reconhecidos; use regras quando o LLM não estiver disponível.

## 7. Algoritmo (busca "ao longo da rota") — resumo
1. Decodificar polilinha → lista de coordenadas.
2. Amostrar a rota a cada X metros (ex.: 500–1000 m).
3. Para cada ponto amostrado, chamar Places Nearby com radius pequeno (ex.: 200–500 m).
4. Agregar candidatos (deduplicar por `place_id`).
5. Para cada candidato, estimar impacto:
   - calcular `lateral_distance` (distância perpendicular à rota);
   - estimar `added_time` via Distance Matrix ou re-request de Directions incluindo o waypoint;
6. Rankear por `added_time` (ou política personalizada: menor desvio + relevância).
7. Retornar top N com métricas para exibir no chat.

Observações de performance: reduzir sampling, cache por segmento, agrupar requests async e respeitar rate limits.

## 8. Variáveis de ambiente (exemplo)
- `GOOGLE_MAPS_API_KEY` — key do Maps/Places/Directions.
- `OPENAI_API_KEY` — (opcional) key para NLU/LLM.
- `APP_ENV` — `development`/`production`.

Guarde chaves em `.env` local e não commite.

## 9. Estrutura mínima inicial do repositório
- `backend/`
  - `app/main.py` (FastAPI)
  - `app/routes/nlu.py`
  - `app/routes/route.py`
  - `requirements.txt`
- `apps/app/` (Flutter frontend)
  - `lib/` (mapa, chat, integração com backend)
- `docs/PROJETO.md` (este arquivo)

## 10. Passos imediatos sugeridos
- (Feito) Documentação de contexto (este arquivo).
- Gerar esqueleto do backend (FastAPI) com endpoints `nlu/parse` e `route/find_along`.
- Criar endpoint de exemplo que aceita texto e retorna intent hardcoded (para testes do Flutter).
- Criar tela Flutter mínima (mapa + chat) que envia mensagens ao backend.

## 11. Riscos e mitigação
- Rate limits nas APIs de mapa → implementar cache e reduzir sampling.
- Custos API (Places/Directions) → usar chave de desenvolvimento e estimar custos; considerar alternativas OSM para protótipo.
- Precisão do LLM → usar schema de confirmação antes de aplicar alterações na rota.

## 12. Referências rápidas
- Google Directions API: https://developers.google.com/maps/documentation/directions
- Google Places API: https://developers.google.com/maps/documentation/places/web-service/overview
- FastAPI: https://fastapi.tiangolo.com/

---

Se quiser, eu já gero o esqueleto do backend em FastAPI com os endpoints básicos e um `README.md` com instruções de execução. Deseja que eu faça isso agora?