# Bass CDN

Site estático para criar coleções compartilhadas no Firebase Realtime Database e reproduzir links diretos de vídeo/áudio. O site identifica HLS (`.m3u8`), MPEG-DASH (`.mpd`), MP4/MOV/3GP, WebM, Ogg, áudio comum e links do YouTube/Vimeo. Usa HLS.js e dash.js; formatos diretos dependem dos codecs suportados pelo navegador.

## Configuração do Firebase

1. Crie um projeto Firebase e um Realtime Database. Em **Authentication > Sign-in method**, habilite **Anonymous**.
2. Em **Realtime Database > Rules**, publique as regras do arquivo `database.rules.json` (ou importe-as no console). Essas regras permitem leitura e escrita aos usuários autenticados anonimamente; coleções são públicas para qualquer visitante do site.
3. No GitHub, abra **Settings > Secrets and variables > Actions > Variables** e crie as variáveis abaixo com os valores de **Firebase console > Project settings > Your apps > Web app config**:
   - `FIREBASE_API_KEY`
   - `FIREBASE_AUTH_DOMAIN`
   - `FIREBASE_DATABASE_URL`
   - `FIREBASE_PROJECT_ID`
   - `FIREBASE_APP_ID`
4. O workflow cria `config.js` durante o deploy. Esses identificadores de cliente são incluídos no JavaScript público do site; não coloque credenciais administrativas, service-account keys ou senhas neles.

Sem todas as variáveis o site abre em modo local, sem sincronização entre pessoas. Depois de configurar o Pages em **Settings > Pages > Build and deployment > Source: GitHub Actions**, um novo push ou a execução manual do workflow publica as mudanças.

## Compatibilidade do Rave e mídia

O site reproduz no navegador quando a URL, os codecs e o servidor permitem. Ele também expõe o link original para abrir/copiar, mas não consegue fazer o Rave detectar uma página como um provedor de vídeo nem contornar CORS, autenticação, expiração ou restrições do servidor de origem. HLS/DASH podem funcionar neste player e ainda assim não ser aceitos pelo Rave. O projeto não hospeda nem retransmite os vídeos.
