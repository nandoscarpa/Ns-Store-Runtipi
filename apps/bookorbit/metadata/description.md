# BookOrbit

BookOrbit é uma plataforma auto-hospedada para organizar e ler ebooks, PDFs, audiobooks e quadrinhos.

## Antes de instalar

- Configure uma URL acessível para o aplicativo.
- Defina valores fortes e exclusivos para a senha do PostgreSQL, `JWT_SECRET` e `SETUP_BOOTSTRAP_TOKEN`.
- A biblioteca é montada em `/books`, somente leitura, a partir de `media/data/ebooks` na raiz do Runtipi. Coloque sua biblioteca nessa pasta ou ajuste o volume no app antes de instalar.

## Primeiro acesso

Abra a URL configurada e conclua o assistente inicial usando o `SETUP_BOOTSTRAP_TOKEN`. Guarde esse token durante a configuração inicial.

## Dados persistentes

- Banco de dados: diretório persistente `postgres/`.
- Dados da aplicação: diretório persistente `app/`.
- Biblioteca: `/books`, montada como somente leitura para proteger os arquivos originais.

Documentação oficial: https://bookorbit.app/installation
