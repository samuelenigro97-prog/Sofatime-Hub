# Changelog

Formato ispirato a [Keep a Changelog](https://keepachangelog.com/it/1.1.0/).

## [Unreleased]

### Aggiunto
- Backup completo in upload: `POST /api/upload-backup` salva anche tutti i file dello zip (visti inclusi) nel secondo file Gist `sofa_time_full.json`, per la sync Nuvio <-> Sofa Time v2.
- `GET /api/backup`: restituisce il backup completo (protetto da `UPLOAD_TOKEN` o `CLEAR_CACHE_TOKEN`).
- Licenza MIT (`LICENSE.md`).

### Rimosso
- Scrobbler Stremio e sincronizzazione Simkl (live sync): rimossi, non più usati. L'addon ora espone solo i cataloghi Sofa Time e gli endpoint di backup/sync Nuvio.
- Template GitHub per bug report, feature request e pull request.
- Runbook release manuale in `docs/RELEASE.md`.
- Supporto Docker self-hosted (`Dockerfile`, `.dockerignore`, `docker-compose.yml`).

### Da automatizzare quando il permesso `workflow` sarà attivo
- Workflow CI `test.yml` su main con Node 18 e 20.
- Generazione changelog da commit/PR.
- Release GitHub con artifact addon e immagine Docker.
