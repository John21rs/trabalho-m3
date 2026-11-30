# Trabalho M3 — Federação de Credenciais com Keycloak (OAuth 2.0 / OpenID Connect)

Disciplina: **Segurança de Sistemas Computacionais** (UNIVALI • 2026/2)  
Prof. Ramicés dos Santos Silva

## Equipe
- **Diego Fonseca da Silva** — Parte A (Construção da federação OIDC e análise LGPD)
- **Leonardo Pacheco B Dias** — Parte B (Fluxos Authorization Code + PKCE, Device Grant e `curl`)
- **Gustavo Gonçalves Trindade** — Parte C (Experimentos de ataques/defesas) e Modelagem STRIDE
- **João Victor Rodrigues Santos** — Desafio MFA (Níveis 1–3), Segundo Provedor Mock OIDC, Exportação e Git

## Estrutura de `trabalho3/`
- `trabalho3/docker-compose.yml` — Orquestração local (`idp-univali`, `kc-portal` e perfil opcional `alternativo` com `mock-oauth2-server`).
- `trabalho3/comandos_curl.sh` — Comandos organizados bloco a bloco (B1–B4, C1–C7, MFA Nível 3 e Seção 9), com **todos os segredos substituídos por marcadores**.
- `trabalho3/ferramentas/oidc_lab.py` — Utilitário Python (PKCE, decodificação e adulteração controlada de JWT para testes locais).
- `trabalho3/LEIA-ME.md` — Guia rápido de execução local.
- `trabalho3/ROTEIRO_APRESENTACAO_15MIN.md` — Roteiro cronometrado da demonstração ao vivo (15 minutos).

## Aviso de Segurança
Nenhum segredo de cliente, senha ou token real é armazenado neste repositório. Preencha os marcadores localmente em variáveis de ambiente antes de executar os comandos.
