# qualevar-midia

Repositório **público** que hospeda apenas os arquivos de mídia já aprovados para publicação nas redes sociais do
Qual Levar (Instagram e demais plataformas). As plataformas buscam as imagens e vídeos por estes endereços públicos.

- Contém somente imagens e vídeos destinados à publicação pública.
- Não contém código-fonte, credenciais, tokens, relatórios, documentos internos ou dados comerciais.
- Cada arquivo leva no nome os 12 primeiros caracteres do seu SHA-256 (identificador de versão); um arquivo nunca é
  substituído: uma nova versão gera um novo nome. Antes de publicar, a automação confere o hash completo.
- Estrutura: `kits/<kit>/<formato>/<arquivo>.<hash>.<ext>`.
