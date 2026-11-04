# archr-modules

Lista de módulos revisados pelo projeto ArchR para a Loja de módulos do
[archr-launcher](https://github.com/archr-linux/archr-launcher).

A Loja lista todo repositório público com o tópico `archr-launcher-module`.
Os que estão aqui ganham o selo **Revisado pelo ArchR** e aparecem primeiro.

Cada release deste repositório traz dois assets:

- `reviewed.json`: `serial` (sobe a cada publicação), `expires` (segundos
  desde 1970) e `modules`, com o repositório e o digest SHA-256 do pacote
  `.tar.gz` revisado;
- `reviewed.json.sig`: a assinatura Ed25519 do arquivo inteiro (128 dígitos
  hex), feita com a chave do projeto, que nunca sai da máquina do mantenedor.

O launcher só aceita a última release com assinatura válida, `expires` no
futuro e `serial` maior ou igual ao último que viu. Publicar outro pacote no
repositório do módulo tira o selo até uma nova revisão.

Para pedir revisão, abra uma issue com o link da release do módulo.
Detalhes: `docs/modulos.md`, seção 8, no repositório do launcher.

*The ArchR-reviewed module list for the archr-launcher module store: a signed
`reviewed.json` per release.*
