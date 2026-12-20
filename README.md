# Bass CDN

Site estático para organizar coleções e reproduzir links HTTP(S) de vídeo MP4 e HLS (`.m3u8`). A interface usa localStorage: coleções e itens permanecem no navegador onde foram criados e não são compartilhados com outras pessoas.

## Publicação

O site é servido pelo GitHub Pages a partir da branch `main`, raiz (`/`). O player usa HLS.js via CDN para navegadores sem suporte HLS nativo. A reprodução remota depende de URL válida, permissões do servidor de origem e cabeçalhos CORS apropriados. Este projeto não hospeda nem retransmite mídia.
