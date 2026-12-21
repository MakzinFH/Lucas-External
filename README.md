# Lucas External

Este repositório guarda só o loader publicado em Releases.

Não envie código-fonte, `.env`, secret do KeyAuth nem chave de criptografia.

## Publicar o loader

1. Abra **Releases** e crie um release novo.
2. Use uma tag, por exemplo `v1`.
3. Anexe o arquivo do loader, por exemplo `LucasExternalLoader.exe`.
4. Publique o release.
5. Copie o link direto do `.exe` anexado.
6. Cole esse link na variável pública `update_link` do KeyAuth, no app **Lucas External**.
7. Na variável pública `loader_version`, coloque a mesma versão gravada no loader.

O download automático só funciona se o link do `.exe` abrir sem login.
