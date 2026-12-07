# Ns-Store-Runtipi

Loja comunitária de apps para [Runtipi](https://runtipi.io), mantida para uso pessoal e experimentação.

## Estrutura

Cada pasta de primeiro nível representa um app da loja. Para adicionar um app, envie a pasta completa do app para a raiz deste repositório, mantendo `config.json`, `docker-compose.yml` e `metadata/`.

```text
Ns-Store-Runtipi/
├── README.md
└── securo-finance/
    ├── config.json
    ├── docker-compose.yml
    └── metadata/
        ├── description.md
        └── logo.jpg
```

## Adicionar esta loja ao Runtipi

1. Crie um repositório **público** no GitHub com o nome `Ns-Store-Runtipi`.
2. Envie o conteúdo deste ZIP para a **raiz** do repositório. Não envie uma pasta extra `Ns-Store-Runtipi` dentro dele.
3. No Runtipi, abra **Settings → App Stores** (o nome pode variar conforme a versão).
4. Adicione a URL do repositório, por exemplo `https://github.com/SEU-USUARIO/Ns-Store-Runtipi`.
5. Atualize/recarregue o catálogo da loja.

## Atenção: Securo Finance

O app `securo-finance` é uma adaptação comunitária inicial e ainda não foi validada em produção. Teste primeiro sem dados financeiros reais e faça backup antes de atualizar ou remover o app. As imagens usam a tag `latest`, então versões futuras podem alterar o comportamento.

A configuração gera uma senha própria para o banco e uma chave própria para esta instalação. Guarde os dados de configuração e os backups em local seguro.
