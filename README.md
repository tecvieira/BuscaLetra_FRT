# BuscaLetra_FRT

Sistema web local, serve para identificar o arquivo de programação FRT correto a partir das vistas instaladas no veículo.

## Para que serve

Cada combinação de painel possui uma identificação por letra — por exemplo, `A`, `B`, `C` ou `AA` — que representa a configuração correspondente ao arquivo de programação FRT a ser enviado ao veículo.

Ao informar as cinco vistas do painel, o sistema compara essas medidas com a base cadastrada e retorna:

- a letra identificadora do arquivo FRT;
- a versão compatível (`VERSÃO 11` ou `VERSÃO 12`);
- observações relacionadas ao painel;
- todas as correspondências existentes, caso a mesma combinação esteja vinculada a mais de uma identificação.

Isso facilita a consulta antes do envio do arquivo de programação para os painéis do veículo.

## Como identificar o arquivo

Informe os seguintes campos, nesta ordem:

1. **Frontal superior**
2. **Frontal inferior**
3. **Interna**
4. **Lateral**
5. **Traseira**

Exemplo de consulta em lote:

```text
16X144;13X64;8X64;8X80;16X32
13X128;13X64;8X64;8X80;13X32
```

Também é possível separar as cinco vistas por tabulação ou por vírgula. Cada combinação pode ser usada para confirmar a letra do painel e selecionar o arquivo FRT correspondente.

> O sistema identifica o painel pela combinação cadastrada das vistas. Sempre confira a versão e as observações exibidas antes de enviar o arquivo ao veículo.

## Funcionalidades

- Consulta rápida pelas cinco vistas do painel.
- Consulta em lote de até 15 configurações.
- Cadastro de veículos, com carro, letra e versão em [carros.html](carros.html).
- Cadastro de novos painéis e letras identificadoras.
- Edição e exclusão de registros.
- Pesquisa por letra, versão ou vista.
- Relatório com a quantidade de painéis por versão.
- Exportação de backup em JSON.
- Exportação da base em planilha CSV.
- Importação de backup JSON.

## Armazenamento dos dados

Esta aplicação funciona no navegador e não depende de servidor próprio.

Os registros são armazenados no `localStorage` do navegador do dispositivo. Por esse motivo:

- os dados podem variar entre navegadores e computadores;
- limpar os dados do navegador pode apagar a base cadastrada;
- recomenda-se usar a opção de exportação para manter uma cópia do cadastro.

## Cadastro e administração

Os registros iniciais já estão incorporados ao código na página [index.html](index.html).

A inclusão, edição e exclusão de painéis são protegidas por senha administrativa. Os backups JSON podem ser exportados e restaurados pela seção **Backup de dados**.

Ao importar um backup:

1. confirme que o arquivo é o esperado;
2. exporte a base atual antes da substituição, quando necessário;
3. importe o arquivo JSON;
4. aguarde a aplicação substituir os registros atuais.

## Como executar

Não é necessária instalação de dependências.

1. Abra o arquivo [index.html](index.html) diretamente no navegador.
2. Ou publique os arquivos em GitHub Pages ou em outro servidor web estático.

## Estrutura do projeto

- `index.html`: interface, base inicial, consultas, cadastro, relatórios e backup.
- `carros.html`: tabela de veículos com carro, letra e versão.
- `LICENSE`: licença MIT do projeto.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
