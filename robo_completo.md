# Robô Completo — Automação YouTube & TikTok

## Visão Geral
Este documento descreve a arquitetura completa do robô automatizador para criação e publicação de conteúdo em múltiplas plataformas.

## Fluxo Geral
1. Entrada de título/tema.
2. Geração de roteiro via LLM.
3. Geração de áudio via Google AI Studio (TTS).
4. Renderização de vídeo usando FFmpeg.
5. Upload automático para YouTube e TikTok.
6. Log e notificação.

## Componentes
- **GPT**: criação de roteiros, SEO, descrições.
- **Google AI Studio**: narração TTS.
- **FFmpeg**: montagem de vídeo.
- **SUNO**: trilhas sonoras.
- **APIs de Upload**: YouTube/TikTok.

## Estrutura de Pastas
```
/robot/
    /scripts/
    /assets/
    /output/
    config.yaml
    main.py
```

## Exemplos de Scripts
### Chamada TTS (Python)
```python
import requests, base64

API_KEY = "SUA_KEY"
url = f"https://generativelanguage.googleapis.com/v1beta/models/text-to-speech@002:generate?key={API_KEY}"
payload = {...}
# restante conforme blueprint
```

### Renderização FFmpeg
```bash
ffmpeg -i narracao.mp3 -loop 1 -i imagem.png -c:v libx264 -t 60 output.mp4
```

## Publicação YouTube
- Usar YouTube Data API v3.
- Upload com metadados.

## Publicação TikTok
- Chamada REST usando token.

## Próximos Passos
1. Criar repositório GitHub.
2. Subir este arquivo.
3. Adicionar scripts gerados.
4. Configurar ambiente (n8n/Pipedream ou servidor).
