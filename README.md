# http-delegua

Cliente HTTP, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`http`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-http`](https://github.com/DesignLiquido/delegua-http), que o delegua-node usa para `importar ... de "http"` e que é feito sobre o axios.

Depende do pacote [`json`](https://github.com/DesignLiquido/json-delegua).

## Uso

```delegua
importar tudo como http de "http"

var cliente = http.novoClienteHttp("https://viacep.com.br/ws", 10000)
var resposta = cliente.requisicaoGet("/01310100/json/")
escreva(resposta.codigoStatus, resposta.dados["logradouro"])     // 200 Avenida Paulista

var api = http.novoClienteHttp("http://localhost:3000", 5000, { "Authorization": "Bearer ..." })
var criado = api.requisicaoPost("/itens", { "nome": "caneta" })   // corpo enviado como JSON
escreva(criado.codigoStatus, criado.dados)

tente {
    api.requisicaoDelete("/itens/999")
} pegue (erro) {
    escreva(erro)                                                  // Request failed with status code 404
}
```

## Interface

| | |
|---|---|
| `novoClienteHttp(urlBase = "", tempoMaximo = 5000, cabecalhos = {})` | Cria um `ClienteHttp`. `tempoMaximo` em milissegundos; `cabecalhos` vão em todas as requisições. |
| `cliente.requisicaoGet(sufixo, cabecalhos?)`, `requisicaoDelete(sufixo, cabecalhos?)` | Requisições sem corpo. |
| `cliente.requisicaoPost(sufixo, corpo, cabecalhos?)`, `requisicaoPut`, `requisicaoPatch` | Requisições com corpo. |
| `RespostaHttp` | `codigoStatus`, `mensagemStatus`, `dados` e, a mais em relação ao delegua-http, `cabecalhos` (nomes em minúsculas). |

Como no axios:

- o endereço é a base mais o sufixo, unidos por uma barra; um sufixo absoluto (`http://...`, `//...`) é usado como está;
- dicionários e vetores vão como JSON (`Content-Type: application/json`); textos, como estão (`application/x-www-form-urlencoded`, se nenhum `Content-Type` for dado);
- `dados` é o JSON da resposta analisado, ou o texto, se não for JSON (vazio: `""`);
- redirecionamentos (301, 302, 303, 307, 308) são seguidos, até 5; 303, e 301 ou 302 após um POST, viram GET;
- códigos fora de 2xx lançam `"Request failed with status code N"`; tempo esgotado, `"timeout of Nms exceeded"`.

## Como as requisições são feitas

- `http://`: pelo módulo `rede` (TCP), com HTTP/1.1 escrito em Delégua: `Connection: close`, corpo com `Content-Length` ou em pedaços (`chunked`).
- `https://`: pelo programa `curl` (que precisa estar no `PATH`), já que Delégua não tem TLS.

Para testes, o campo `transporte` do cliente aceita uma função que recebe o pedido (`{ metodo, url, cabecalhos, corpo, tempoMaximo }`) e devolve a resposta (`{ codigo, mensagem, cabecalhos, corpo }`), sem acessar a rede.

## Diferenças em relação ao delegua-http

- O delegua-http (axios) segue redirecionamentos e respeita proxies do ambiente pelo Node.js; aqui não há suporte a proxies, compressão (`gzip`) nem conexões persistentes.
- Mensagens de erro de conexão são próprias (`"Falha ao conectar a host:porta: ..."`); as de status e de tempo esgotado são as do axios.

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Para o `deldel`, instale (ou ligue) os pacotes [`testes`](https://github.com/DesignLiquido/testes-delegua) e `json` em `pacotes/llvm/`. Os testes usam um transporte falso; o acesso à rede foi conferido à parte contra um servidor local em Delégua (JSON, pedaços, redirecionamento, eco de POST/PUT, 404 e tempo esgotado) e contra serviços HTTPS, com resultado idêntico no `deldel` e no delegua-node.
