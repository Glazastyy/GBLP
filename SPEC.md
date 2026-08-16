# GBLP/1 — Glazast Blocklist Lookup Protocol

## Especificação Técnica do Protocolo de Consulta, Distribuição e Interoperabilidade de Blocklists

### Status deste documento

Este documento especifica a versão 1 do protocolo `GBLP`, denominado `Glazast Blocklist Lookup Protocol`.

O protocolo define formatos, convenções, mecanismos de consulta, codificação, normalização, transporte e representação de respostas para sistemas de blocklist e reputação.

Esta especificação é independente de linguagem de programação, sistema operacional, banco de dados, framework, arquitetura interna ou tecnologia de armazenamento.

Uma implementação é considerada compatível com `GBLP/1` quando implementa os requisitos normativos desta especificação aplicáveis aos transportes que declara suportar.

---

# 1. Convenções normativas

Os termos abaixo possuem significado normativo.

`MUST` ou `DEVE` indica um requisito obrigatório.

`MUST NOT` ou `NÃO DEVE` indica uma proibição absoluta.

`REQUIRED` ou `OBRIGATÓRIO` indica que o elemento é necessário para conformidade.

`SHOULD` ou `DEVERIA` indica uma recomendação forte que pode ser ignorada somente quando houver razão técnica justificada.

`SHOULD NOT` ou `NÃO DEVERIA` indica comportamento normalmente indesejado.

`MAY` ou `PODE` indica comportamento opcional.

Uma implementação NÃO DEVE interpretar exemplos deste documento como limitações do protocolo além do que estiver explicitamente definido como requisito normativo.

---

# 2. Escopo

O `GBLP/1` define consultas para cinco classes fundamentais de indicadores:

```text
mail
domain
ipv4
ipv6
url
```

O protocolo define quatro mecanismos principais de acesso:

```text
HTTP GET
HTTP POST
DNS
LIST
```

O protocolo também define:

```text
normalização
codificação
representação canônica
resultado binário de listagem
pontuação
categorias
metadados
erros
autenticação
versionamento
cache
privacidade
interoperabilidade
```

O protocolo NÃO define:

```text
banco de dados
linguagem de programação
framework
algoritmo interno de armazenamento
interface administrativa
sistema operacional
política comercial
modelo de cobrança
```

---

# 3. Identificação do protocolo

O identificador textual do protocolo é:

```text
GBLP
```

A versão definida por este documento é:

```text
GBLP/1
```

Representação curta:

```text
GBL1
```

Uma resposta que exponha versão do protocolo DEVE utilizar:

```text
GBLP/1
```

ou, quando limitações de tamanho justificarem:

```text
GBL1
```

---

# 4. Modelo conceitual

Uma consulta GBLP consiste logicamente em:

```text
TYPE
VALUE
```

onde `TYPE` identifica a classe do objeto consultado e `VALUE` contém seu valor.

Exemplo:

```text
TYPE  = domain
VALUE = glazastov.com
```

A operação lógica é denominada:

```text
LOOKUP(TYPE, VALUE)
```

O resultado mínimo deve determinar:

```text
listed
```

com valor booleano:

```text
true
false
```

---

# 5. Tipos de indicadores

Os identificadores de tipo são case-sensitive e DEVEM ser transmitidos em letras minúsculas.

Valores válidos em `GBLP/1`:

```text
mail
domain
ipv4
ipv6
url
```

Uma implementação NÃO DEVE interpretar:

```text
MAIL
Domain
IpV4
```

como identificadores canônicos.

Uma implementação PODE aceitar tais formas como extensão tolerante de entrada, porém DEVE convertê-las para a forma canônica antes do processamento.

---

# 6. Tipo `mail`

O tipo:

```text
mail
```

representa um endereço de correio eletrônico.

Exemplos:

```text
admin@glazastov.com
security@glazastyy.com
abuse@glazasty.com
postmaster@glazastov.de
```

Representação de lista:

```text
mail:admin@glazastov.com
```

---

# 7. Tipo `domain`

O tipo:

```text
domain
```

representa um nome de domínio DNS.

Exemplos:

```text
glazastov.com
glazastyy.com
glazasty.com
glazastov.de
mail.glazastov.com
smtp.glazastyy.com
```

Representação de lista:

```text
domain:glazastov.com
```

---

# 8. Tipo `ipv4`

O tipo:

```text
ipv4
```

representa um endereço IPv4 individual.

Exemplo:

```text
192.0.2.10
```

Representação:

```text
ipv4:192.0.2.10
```

O núcleo de `GBLP/1` define consultas de endereço individual.

Suporte a prefixos CIDR PODE existir como extensão.

Quando CIDR for suportado, seu tipo continua sendo:

```text
ipv4
```

Exemplo:

```text
ipv4:192.0.2.0/24
```

---

# 9. Tipo `ipv6`

O tipo:

```text
ipv6
```

representa um endereço IPv6 individual.

Exemplo:

```text
2001:db8::1
```

Representação:

```text
ipv6:2001:db8::1
```

CIDR PODE ser suportado como extensão:

```text
ipv6:2001:db8::/48
```

---

# 10. Tipo `url`

O tipo:

```text
url
```

representa um URL absoluto.

Exemplos:

```text
https://glazastov.com/login
https://glazastyy.com/download
https://glazasty.com/path?a=1
https://glazastov.de/
```

Representação:

```text
url:https://glazastov.com/login
```

---

# 11. Representação canônica

Antes de qualquer:

```text
lookup
hash
comparação
cache
resposta
consulta DNS derivada
```

o valor DEVE ser normalizado.

A normalização DEVE ser determinística.

Duas implementações conformes DEVEM produzir o mesmo valor normalizado para a mesma entrada semanticamente equivalente nos casos explicitamente cobertos por esta especificação.

---

# 12. Normalização de domínio

Um valor `domain` DEVE:

```text
ser convertido para lowercase
ter ponto terminal removido
ser convertido para representação ASCII compatível com IDNA quando necessário
ser validado como nome de domínio
```

Entrada:

```text
GLAZASTOV.COM.
```

Resultado:

```text
glazastov.com
```

Entrada:

```text
Mail.Glazastyy.COM
```

Resultado:

```text
mail.glazastyy.com
```

O protocolo NÃO DEVE aceitar como `domain`:

```text
https://glazastov.com
glazastov.com/path
user@glazastov.com
```

---

# 13. Ponto terminal de domínio

O nome DNS:

```text
glazastov.com.
```

DEVE ser normalizado para:

```text
glazastov.com
```

O ponto terminal NÃO faz parte do valor canônico GBLP.

---

# 14. Normalização de e-mail

Um endereço `mail` DEVE ser separado conceitualmente em:

```text
local-part
domain-part
```

Exemplo:

```text
Security@GLAZASTOV.COM
```

DEVE ser normalizado para:

```text
Security@glazastov.com
```

O domínio DEVE seguir as regras normativas de `domain`.

O local-part NÃO DEVE ser convertido automaticamente para lowercase.

Portanto:

```text
Security@glazastov.com
```

e:

```text
security@glazastov.com
```

PODEM representar entradas diferentes.

Uma implementação PODE oferecer política adicional de equivalência, mas essa equivalência NÃO faz parte do protocolo principal.

---

# 15. Espaços em e-mail

Espaços externos DEVEM ser removidos antes da validação.

Entrada:

```text
 admin@glazastov.com 
```

Resultado:

```text
admin@glazastov.com
```

Espaços internos inválidos NÃO DEVEM ser silenciosamente removidos.

---

# 16. Normalização IPv4

Um valor IPv4 DEVE utilizar exclusivamente representação decimal pontuada:

```text
A.B.C.D
```

Cada componente DEVE estar entre:

```text
0
255
```

Entrada válida:

```text
192.0.2.25
```

Representações alternativas NÃO DEVEM fazer parte da forma canônica.

Uma implementação conforme DEVERIA rejeitar formas ambíguas como:

```text
0300.0000.0002.0025
0xC0000219
3221226009
```

---

# 17. Normalização IPv6

IPv6 DEVE ser interpretado numericamente e convertido para uma representação textual canônica consistente.

Hexadecimais DEVEM ser representados em lowercase.

Entrada:

```text
2001:0DB8:0000:0000:0000:0000:0000:0001
```

Forma canônica:

```text
2001:db8::1
```

---

# 18. Normalização de URL

Um URL DEVE ser absoluto.

Exemplo válido:

```text
https://glazastov.com/login
```

Exemplo inválido:

```text
/login
```

A normalização DEVE incluir:

```text
scheme em lowercase
hostname em lowercase
normalização IDNA do hostname
remoção de porta padrão
remoção de fragment
```

Entrada:

```text
HTTPS://GLAZASTOV.COM:443/login#section
```

Resultado:

```text
https://glazastov.com/login
```

---

# 19. Portas padrão

As seguintes portas DEVEM ser removidas quando corresponderem ao esquema:

```text
http:80
https:443
```

Entrada:

```text
https://glazastyy.com:443/path
```

Resultado:

```text
https://glazastyy.com/path
```

Uma porta não padrão DEVE ser preservada.

Entrada:

```text
https://glazastyy.com:8443/path
```

Resultado:

```text
https://glazastyy.com:8443/path
```

---

# 20. Fragmentos de URL

Fragmentos iniciados por:

```text
#
```

NÃO fazem parte da representação canônica.

Entrada:

```text
https://glazasty.com/login#form
```

Resultado:

```text
https://glazasty.com/login
```

---

# 21. Query string

A query string DEVE ser preservada.

Exemplo:

```text
https://glazastov.de/search?q=test
```

Parâmetros NÃO DEVEM ser automaticamente reordenados.

Portanto:

```text
https://glazastov.com/?a=1&b=2
```

e:

```text
https://glazastov.com/?b=2&a=1
```

DEVEM permanecer valores distintos em `GBLP/1`.

---

# 22. Identificador lógico

Uma entrada é logicamente identificada por:

```text
TYPE ":" NORMALIZED-VALUE
```

Exemplos:

```text
mail:admin@glazastov.com
domain:glazastyy.com
ipv4:192.0.2.10
ipv6:2001:db8::1
url:https://glazasty.com/login
```

---

# 23. Resultado básico

Toda consulta válida deve produzir logicamente um objeto contendo no mínimo:

```text
listed
```

`listed=true` significa:

```text
o indicador corresponde a uma entrada ativa
```

`listed=false` significa:

```text
nenhuma entrada ativa foi encontrada
```

Ausência da entrada NÃO representa erro.

---

# 24. Pontuação

Uma resposta PODE conter:

```text
score
```

O valor DEVE ser inteiro no intervalo:

```text
0..100
```

Interpretação recomendada:

```text
0       nenhuma reputação negativa
1-24    sinal fraco
25-49   suspeito
50-74   risco significativo
75-89   alta confiança
90-99   confiança muito alta
100     classificação explícita
```

A pontuação NÃO determina obrigatoriamente uma política de bloqueio.

O consumidor decide como interpretar `score`.

---

# 25. Categorias

Uma resposta PODE possuir zero ou mais categorias.

Categorias básicas registradas por esta especificação:

```text
spam
phishing
malware
fraud
bruteforce
botnet
scanner
abuse
exploit
credential-theft
command-and-control
suspicious
compromised
disposable
proxy
vpn
tor
crawler
scraper
other
```

Implementações PODEM criar categorias adicionais.

Categorias customizadas DEVERIAM utilizar namespace privado.

Exemplo:

```text
x-glazast-malicious-mailer
```

---

# 26. Objeto lógico de resposta

O modelo completo recomendado é:

```json
{
  "protocol": "GBLP/1",
  "success": true,
  "query": {
    "type": "domain",
    "value": "GLAZASTOV.COM.",
    "normalized": "glazastov.com"
  },
  "result": {
    "listed": true,
    "score": 95,
    "categories": [
      "spam"
    ]
  }
}
```

Campos adicionais PODEM ser incluídos.

---

# 27. Metadados opcionais

Uma resposta PODE conter:

```text
reason
firstSeen
lastSeen
expires
source
reference
```

Exemplo:

```json
{
  "listed": true,
  "score": 90,
  "categories": [
    "phishing"
  ],
  "reason": "Observed phishing activity",
  "firstSeen": "2026-08-01T12:00:00Z",
  "lastSeen": "2026-08-16T14:30:00Z",
  "expires": null
}
```

Datas DEVEM utilizar UTC e formato de data/hora interoperável baseado em ISO 8601.

Representação recomendada:

```text
2026-08-16T19:30:00Z
```

---

# 28. Transporte HTTP

Uma implementação HTTP conforme DEVE utilizar HTTPS quando exposta por rede não confiável.

A base recomendada para os exemplos desta especificação será:

```text
https://glazastov.com/bl/v1/
```

Os demais domínios do usuário serão empregados em valores de consulta e exemplos de interoperabilidade:

```text
glazastyy.com
glazasty.com
glazastov.de
```

---

# 29. Endpoint HTTP GET

O endpoint canônico é:

```text
GET /bl/v1/check
```

Forma:

```text
GET /bl/v1/check?<type>=<value>
```

Tipos:

```text
mail
domain
ipv4
ipv6
url
```

---

# 30. GET de domínio

Exemplo:

```text
https://glazastov.com/bl/v1/check?domain=glazastyy.com
```

Outro:

```text
https://glazastov.com/bl/v1/check?domain=glazastov.de
```

---

# 31. GET IPv4

Exemplo:

```text
https://glazastov.com/bl/v1/check?ipv4=192.0.2.10
```

---

# 32. GET IPv6

O endereço DEVE ser percent-encoded conforme necessário pelo transporte HTTP.

Exemplo lógico:

```text
2001:db8::1
```

Exemplo HTTP:

```text
https://glazastov.com/bl/v1/check?ipv6=2001%3Adb8%3A%3A1
```

---

# 33. Codificação de `mail` em GET

Por questões de interoperabilidade e privacidade superficial, `mail` DEVE ser transportado em `Base64URL` quando usado em query string.

Valor:

```text
admin@glazastov.com
```

Forma:

```text
https://glazastov.com/bl/v1/check?mail=<BASE64URL>
```

O servidor DEVE decodificar Base64URL antes da normalização.

---

# 34. Codificação de `url` em GET

URLs consultadas DEVEM ser codificadas com Base64URL quando transportadas em query string.

Valor:

```text
https://glazasty.com/login?a=1&b=2
```

Consulta:

```text
https://glazastov.com/bl/v1/check?url=<BASE64URL>
```

Isso evita conflitos entre os delimitadores da URL consultada e da URL do endpoint GBLP.

---

# 35. Base64URL

`Base64URL` neste protocolo utiliza o alfabeto:

```text
ABCDEFGHIJKLMNOPQRSTUVWXYZ
abcdefghijklmnopqrstuvwxyz
0123456789
-
_
```

Padding:

```text
=
```

DEVE ser omitido na forma canônica.

Base64URL NÃO fornece:

```text
criptografia
sigilo
autenticação
integridade
```

Ele é apenas um mecanismo de codificação.

---

# 36. Exclusividade de parâmetro GET

Uma requisição `/check` DEVE conter exatamente um tipo de consulta.

Válido:

```text
?domain=glazastyy.com
```

Inválido:

```text
?domain=glazastyy.com&ipv4=192.0.2.10
```

O servidor DEVE rejeitar a segunda forma.

---

# 37. HTTP POST

O endpoint canônico é:

```text
POST /bl/v1/check
```

O corpo canônico utiliza:

```text
application/json
```

Formato:

```json
{
  "type": "domain",
  "value": "glazastyy.com"
}
```

---

# 38. POST de e-mail

```json
{
  "type": "mail",
  "value": "security@glazastov.com"
}
```

No POST, Base64URL NÃO é necessário.

---

# 39. POST IPv4

```json
{
  "type": "ipv4",
  "value": "192.0.2.10"
}
```

---

# 40. POST IPv6

```json
{
  "type": "ipv6",
  "value": "2001:db8::1"
}
```

---

# 41. POST URL

```json
{
  "type": "url",
  "value": "https://glazastov.de/login?a=1"
}
```

---

# 42. Consulta em lote

Uma implementação PODE fornecer:

```text
POST /bl/v1/check/bulk
```

Formato:

```json
{
  "items": [
    {
      "type": "domain",
      "value": "glazastov.com"
    },
    {
      "type": "domain",
      "value": "glazastyy.com"
    },
    {
      "type": "mail",
      "value": "admin@glazasty.com"
    },
    {
      "type": "url",
      "value": "https://glazastov.de/login"
    }
  ]
}
```

---

# 43. Identificadores em bulk

Itens PODEM possuir identificador definido pelo cliente:

```json
{
  "items": [
    {
      "id": "query-001",
      "type": "domain",
      "value": "glazastov.com"
    }
  ]
}
```

Quando `id` for fornecido, a resposta DEVE devolver o mesmo valor associado ao resultado correspondente.

---

# 44. Resposta bulk

```json
{
  "protocol": "GBLP/1",
  "success": true,
  "results": [
    {
      "id": "query-001",
      "type": "domain",
      "value": "glazastov.com",
      "normalized": "glazastov.com",
      "listed": true,
      "score": 80,
      "categories": [
        "spam"
      ]
    }
  ]
}
```

---

# 45. Semântica HTTP de consulta negativa

Uma consulta válida para indicador não listado DEVE retornar sucesso HTTP.

Exemplo:

```text
HTTP 200
```

Corpo:

```json
{
  "protocol": "GBLP/1",
  "success": true,
  "query": {
    "type": "domain",
    "value": "glazastyy.com",
    "normalized": "glazastyy.com"
  },
  "result": {
    "listed": false,
    "score": 0,
    "categories": []
  }
}
```

`404` NÃO DEVE significar "não listado".

---

# 46. Códigos HTTP

Semântica:

```text
200 consulta processada
400 requisição estruturalmente inválida
401 autenticação requerida ou inválida
403 operação proibida
404 recurso HTTP inexistente
405 método HTTP não suportado
413 corpo excede limite
415 tipo de mídia não suportado
422 valor de indicador inválido
429 limite de requisições excedido
500 falha interna
503 serviço temporariamente indisponível
```

---

# 47. Erro HTTP

Formato recomendado:

```json
{
  "protocol": "GBLP/1",
  "success": false,
  "error": {
    "code": "INVALID_DOMAIN",
    "message": "Invalid domain value"
  }
}
```

---

# 48. Códigos de erro GBLP

Códigos registrados:

```text
INVALID_REQUEST
INVALID_TYPE
INVALID_VALUE
INVALID_MAIL
INVALID_DOMAIN
INVALID_IPV4
INVALID_IPV6
INVALID_URL
INVALID_ENCODING
MULTIPLE_QUERY_TYPES
AUTH_REQUIRED
AUTH_INVALID
AUTH_FORBIDDEN
RATE_LIMITED
PAYLOAD_TOO_LARGE
UNSUPPORTED_MEDIA_TYPE
SERVICE_UNAVAILABLE
INTERNAL_ERROR
```

---

# 49. Autenticação HTTP

Uma implementação PODE operar:

```text
sem autenticação
com autenticação
em modo híbrido
```

O mecanismo canônico de autenticação GBLP sobre HTTP é:

```http
Authorization: Bearer <token>
```

Exemplo:

```http
Authorization: Bearer GBLP_TOKEN_VALUE
```

---

# 50. Token em query string

A forma:

```text
?token=...
```

PODE existir por compatibilidade.

Exemplo:

```text
https://glazastov.com/bl/v1/check?token=TOKEN&domain=glazastyy.com
```

Entretanto essa forma NÃO DEVERIA ser utilizada como método preferencial.

Tokens em query strings podem aparecer em:

```text
logs
históricos
proxies
sistemas de observabilidade
analytics
```

---

# 51. Base64 e tokens

Tokens NÃO DEVEM depender de Base64 para segurança.

Codificar:

```text
TOKEN
```

como:

```text
BASE64(TOKEN)
```

NÃO adiciona sigilo.

---

# 52. LIST transport

`GBLP/1` define um formato textual de distribuição denominado:

```text
GBLP-LIST/1
```

MIME recomendado:

```text
text/plain; charset=utf-8
```

---

# 53. Sintaxe básica GBLP-LIST

Cada entrada ocupa uma linha.

Formato:

```text
type:value
```

Exemplos:

```text
mail:abuse@glazastov.com
mail:security@glazastyy.com
domain:glazasty.com
domain:glazastov.de
ipv4:192.0.2.10
ipv6:2001:db8::1
url:https://glazastov.com/login
```

---

# 54. Comentários em lista

Linhas cujo primeiro caractere não branco seja:

```text
#
```

DEVEM ser tratadas como comentário.

Exemplo:

```text
# GBLP-LIST/1
domain:glazastov.com
```

Linhas em branco DEVEM ser ignoradas.

---

# 55. Cabeçalho de lista

Uma lista PODE iniciar com:

```text
# GBLP-LIST/1
```

Exemplo:

```text
# GBLP-LIST/1
# generated: 2026-08-16T19:30:00Z
domain:glazastov.com
domain:glazastyy.com
```

---

# 56. Metadados em linha

A sintaxe estendida PODE utilizar:

```text
|
```

como separador de propriedades.

Exemplo:

```text
domain:glazastov.com|score=95|category=spam,phishing
```

Outro:

```text
mail:admin@glazastyy.com|score=80|category=spam
```

Consumidores que implementam apenas o formato mínimo PODEM ignorar atributos desconhecidos.

---

# 57. Atributos de lista registrados

Os atributos inicialmente registrados são:

```text
score
category
reason
source
first_seen
last_seen
expires
```

Exemplo:

```text
domain:glazasty.com|score=100|category=phishing|source=manual
```

---

# 58. Escaping no formato LIST

Caso um valor ou metadado necessite representar caracteres reservados do formato, a implementação DEVE utilizar percent-encoding.

Caracteres reservados:

```text
|
=
%
```

O valor principal do indicador DEVE ser interpretado de acordo com seu tipo antes de qualquer parsing de extensão.

---

# 59. Endpoints de lista

Forma recomendada:

```text
GET /bl/v1/list
GET /bl/v1/list/mail
GET /bl/v1/list/domain
GET /bl/v1/list/ipv4
GET /bl/v1/list/ipv6
GET /bl/v1/list/url
```

Exemplos:

```text
https://glazastov.com/bl/v1/list
https://glazastov.com/bl/v1/list/domain
https://glazastov.com/bl/v1/list/mail
```

---

# 60. Cache de listas HTTP

Respostas LIST DEVERIAM suportar:

```text
ETag
Last-Modified
Cache-Control
```

Clientes DEVERIAM utilizar validação condicional quando disponível.

---

# 61. Transporte DNS

`GBLP/1` define uma representação DNS para consultas de baixa latência e alta compatibilidade.

Os exemplos deste documento utilizam:

```text
dns.glazastov.com
```

Namespaces:

```text
ipv4.dns.glazastov.com
ipv6.dns.glazastov.com
domain.dns.glazastov.com
mail.dns.glazastov.com
url.dns.glazastov.com
```

---

# 62. Princípio de consulta DNS

A consulta deve transformar o indicador em um QNAME determinístico.

Uma resposta positiva utiliza registros:

```text
A
TXT
```

Uma consulta negativa DEVE ser indicada primariamente por:

```text
NXDOMAIN
```

---

# 63. DNS IPv4

Para IPv4, os octetos DEVEM ser invertidos.

Entrada:

```text
192.0.2.45
```

QNAME:

```text
45.2.0.192.ipv4.dns.glazastov.com
```

Consulta:

```text
A 45.2.0.192.ipv4.dns.glazastov.com
```

---

# 64. Resposta positiva IPv4

Resposta mínima:

```text
127.0.0.2
```

Exemplo:

```text
45.2.0.192.ipv4.dns.glazastov.com. A 127.0.0.2
```

---

# 65. Resposta negativa IPv4

Caso o IP não esteja listado:

```text
NXDOMAIN
```

O protocolo NÃO utiliza:

```text
0.0.0.0
```

como resposta canônica de "não listado".

---

# 66. DNS IPv6

IPv6 DEVE ser:

```text
expandido para 32 nibbles hexadecimais
convertido para lowercase
invertido nibble por nibble
separado por pontos
```

Entrada:

```text
2001:db8::1
```

Forma expandida:

```text
20010db8000000000000000000000001
```

Forma invertida:

```text
1.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.8.b.d.0.1.0.0.2
```

QNAME:

```text
1.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.8.b.d.0.1.0.0.2.ipv6.dns.glazastov.com
```

---

# 67. Resposta IPv6

Apesar da entrada consultada ser IPv6, o indicador de resposta GBLP DEVE utilizar registro:

```text
A
```

com endereço na faixa:

```text
127.0.0.0/8
```

Exemplo:

```text
127.0.0.2
```

Isso facilita compatibilidade com consumidores tradicionais de DNSBL.

---

# 68. DNS de domínio

Um domínio normalizado é anexado diretamente ao namespace.

Entrada:

```text
glazastyy.com
```

QNAME:

```text
glazastyy.com.domain.dns.glazastov.com
```

Outro exemplo:

```text
glazastov.de.domain.dns.glazastov.com
```

---

# 69. Subdomínios em DNS

Entrada:

```text
mail.glazasty.com
```

QNAME:

```text
mail.glazasty.com.domain.dns.glazastov.com
```

A hierarquia original DEVE ser preservada.

---

# 70. DNS de e-mail

O endereço de e-mail NÃO DEVE ser inserido literalmente em QNAME.

O valor normalizado DEVE ser transformado em identificador criptográfico.

Algoritmo GBLP/1 obrigatório:

```text
SHA-256
```

Representação DNS recomendada:

```text
Base32 sem padding
```

Fluxo:

```text
mail
   |
   v
normalização
   |
   v
UTF-8
   |
   v
SHA-256
   |
   v
Base32
   |
   v
QNAME
```

---

# 71. Exemplo conceitual de e-mail DNS

Entrada:

```text
admin@glazastov.com
```

Valor normalizado:

```text
admin@glazastov.com
```

Digest:

```text
SHA-256("admin@glazastov.com")
```

Representação:

```text
BASE32-DIGEST
```

QNAME:

```text
BASE32-DIGEST.mail.dns.glazastov.com
```

---

# 72. Motivo para Base32

Um SHA-256 possui:

```text
256 bits
```

Representação hexadecimal:

```text
64 caracteres
```

Uma label DNS tradicional possui limite de:

```text
63 octetos
```

Hexadecimal completo portanto não cabe de forma canônica em uma única label.

Base32 sem padding requer aproximadamente:

```text
52 caracteres
```

e cabe em uma label.

---

# 73. DNS de URL

URLs DEVEM utilizar o mesmo mecanismo de hash.

Fluxo:

```text
URL
  |
  v
normalização
  |
  v
UTF-8
  |
  v
SHA-256
  |
  v
Base32 sem padding
```

Exemplo:

```text
https://glazastov.de/login
```

QNAME:

```text
BASE32-DIGEST.url.dns.glazastov.com
```

---

# 74. Encoding do hash

Para `mail` e `url`, o input do SHA-256 DEVE ser exatamente:

```text
UTF-8(NORMALIZED-VALUE)
```

NÃO adicionar automaticamente:

```text
tipo
salt
null byte
prefixo
sufixo
```

Portanto:

```text
SHA-256(UTF-8("admin@glazastov.com"))
```

é o procedimento normativo.

---

# 75. Case da Base32

O resultado Base32 no QNAME DEVERIA ser representado em lowercase.

Exemplo:

```text
abcd1234....
```

DNS é case-insensitive, porém lowercase é a representação textual canônica GBLP.

---

# 76. Registro A de presença

O código genérico de presença é:

```text
127.0.0.2
```

Significado:

```text
listed
```

Toda implementação DNS compatível DEVE suportar esse código.

---

# 77. Códigos de categoria DNS

Os seguintes códigos são registrados:

```text
127.0.0.2  listed
127.0.0.3  spam
127.0.0.4  phishing
127.0.0.5  malware
127.0.0.6  bruteforce
127.0.0.7  fraud
127.0.0.8  botnet
127.0.0.9  scanner
127.0.0.10 abuse
127.0.0.11 compromised
127.0.0.12 proxy
127.0.0.13 disposable
127.0.0.14 credential-theft
127.0.0.15 command-and-control
127.0.0.16 suspicious
```

---

# 78. Múltiplas categorias DNS

Uma resposta PODE retornar vários registros A.

Exemplo:

```text
127.0.0.2
127.0.0.4
127.0.0.5
```

Significado:

```text
listed
phishing
malware
```

A presença de qualquer código registrado significa:

```text
listed=true
```

---

# 79. Faixa reservada GBLP DNS

`GBLP/1` reserva para retorno:

```text
127.0.0.2 - 127.0.0.255
```

`127.0.0.1` NÃO DEVE representar listagem.

Códigos não conhecidos por um cliente DEVEM ser tratados como:

```text
listed=true
```

sem classificação específica.

---

# 80. TXT DNS

Uma implementação DNS DEVERIA disponibilizar resposta TXT.

Formato:

```text
v=GBL1;listed=1;score=95;cat=spam
```

Outro exemplo:

```text
v=GBL1;listed=1;score=100;cat=phishing,malware
```

---

# 81. Gramática TXT

Estrutura:

```text
key=value
```

Propriedades separadas por:

```text
;
```

Categorias separadas por:

```text
,
```

Exemplo:

```text
v=GBL1;listed=1;score=90;cat=spam,phishing
```

---

# 82. Campos TXT registrados

```text
v
listed
score
cat
reason
src
exp
```

Significados:

```text
v       versão
listed  0 ou 1
score   0..100
cat     categorias
reason  descrição curta
src     origem pública
exp     expiração
```

---

# 83. Privacidade do TXT

Respostas TXT para:

```text
mail
url
```

NÃO DEVEM devolver o valor consultado original.

Exemplo proibido:

```text
mail=admin@glazastov.com
```

Exemplo permitido:

```text
v=GBL1;listed=1;score=80;cat=spam
```

---

# 84. Negativa DNS

Um indicador não listado DEVE resultar em:

```text
NXDOMAIN
```

Uma implementação NÃO DEVE retornar:

```text
A 127.0.0.1
```

ou:

```text
TXT "listed=0"
```

como representação primária de ausência.

---

# 85. TTL positivo

TTL positivo recomendado:

```text
300 segundos
```

Uma implementação PODE adotar outro valor.

O valor DEVERIA considerar frequência de atualização e carga esperada.

---

# 86. TTL negativo

TTL negativo recomendado:

```text
60 segundos
```

Isso permite que novos bloqueios sejam propagados rapidamente.

---

# 87. DNS UDP e TCP

Uma implementação DNS pública compatível DEVE aceitar consultas por:

```text
UDP
TCP
```

TCP NÃO DEVE ser omitido.

---

# 88. Recursão DNS

Um servidor GBLP autoritativo NÃO DEVE oferecer recursão aberta em razão da função de blocklist.

---

# 89. DNSSEC

Uma implementação PODE utilizar DNSSEC.

DNSSEC NÃO altera a semântica GBLP.

---

# 90. Consultas DNS autenticadas

`GBLP/1` NÃO define token secreto dentro do QNAME.

É proibido considerar seguro algo como:

```text
TOKEN.glazastyy.com.domain.dns.glazastov.com
```

Tokens em QNAME podem ser:

```text
logados
cacheados
observados
replicados
```

---

# 91. Identificador público de cliente DNS

Uma implementação PODE utilizar identificador público de cliente.

Exemplo:

```text
client123.glazastyy.com.domain.dns.glazastov.com
```

Contudo `client123` NÃO DEVE ser considerado segredo.

Autorização real pode ser estabelecida por mecanismos externos ao protocolo base.

---

# 92. Hash DNS e privacidade

SHA-256 não torna valores de baixa entropia completamente privados.

Por exemplo, um atacante pode testar candidatos conhecidos para:

```text
admin@glazastov.com
abuse@glazastov.com
postmaster@glazastov.com
```

e comparar hashes.

Portanto DNS baseado em hash reduz exposição direta, mas NÃO oferece confidencialidade criptográfica.

Aplicações que exigem privacidade DEVERIAM utilizar HTTPS.

---

# 93. Ordem de processamento HTTP

Uma consulta HTTP DEVE conceitualmente executar:

```text
receber request
validar método
validar autenticação quando necessária
identificar type
decodificar transporte
normalizar value
validar value
executar lookup
serializar resultado
responder
```

---

# 94. Ordem de processamento DNS

Uma consulta DNS DEVE conceitualmente executar:

```text
receber QNAME
identificar namespace
extrair representação
reconstruir ou identificar indicador
executar lookup
mapear resultado para A/TXT/NXDOMAIN
responder
```

---

# 95. Diferença entre invalid e unlisted

Esses estados são semanticamente diferentes.

`INVALID`:

```text
o indicador não pode ser interpretado conforme o tipo
```

`UNLISTED`:

```text
o indicador é válido, porém não está listado
```

HTTP consegue representar ambos diretamente.

DNS possui limitações.

---

# 96. Entrada DNS estruturalmente inválida

Um QNAME inválido para um namespace GBLP NÃO DEVERIA ser interpretado como uma consulta válida não listada.

Uma implementação PODE responder:

```text
NXDOMAIN
```

quando o transporte não permitir representação mais específica.

Logs internos DEVERIAM distinguir:

```text
invalid
unlisted
```

---

# 97. Versionamento HTTP

A versão principal DEVE fazer parte do caminho:

```text
/bl/v1/
```

Uma versão incompatível futura deve utilizar:

```text
/bl/v2/
```

Uma implementação NÃO DEVE alterar silenciosamente semântica incompatível dentro de `/v1/`.

---

# 98. Versionamento DNS

O namespace DNS de `GBLP/1` pode permanecer estável enquanto a semântica dos códigos for compatível.

Mudanças incompatíveis DEVEM utilizar namespace distinto.

Exemplo possível:

```text
ipv4.v2.dns.glazastov.com
```

---

# 99. Versionamento LIST

O formato de lista identifica sua versão por:

```text
# GBLP-LIST/1
```

Um parser DEVERIA ignorar comentários desconhecidos.

---

# 100. Compatibilidade futura

Clientes DEVEM ignorar campos JSON desconhecidos.

Clientes DEVEM ignorar atributos LIST desconhecidos quando possível.

Clientes DNS DEVEM interpretar códigos desconhecidos dentro da faixa GBLP como:

```text
listed=true
```

Essas regras permitem expansão compatível.

---

# 101. Content-Type JSON

Respostas JSON DEVEM utilizar:

```http
Content-Type: application/json; charset=utf-8
```

---

# 102. Encoding textual

Toda representação textual GBLP DEVE utilizar:

```text
UTF-8
```

salvo nos componentes DNS que, por natureza, utilizem representação DNS compatível.

---

# 103. Ordem de propriedades JSON

A ordem das propriedades JSON NÃO possui significado semântico.

Estes dois objetos são equivalentes:

```json
{
  "listed": true,
  "score": 90
}
```

```json
{
  "score": 90,
  "listed": true
}
```

---

# 104. Campos obrigatórios de resposta HTTP

Resposta de sucesso DEVE conter:

```text
protocol
success
query
result
```

`protocol`:

```text
GBLP/1
```

`success`:

```text
true
```

---

# 105. Objeto query

Deve conter:

```text
type
value
normalized
```

Exemplo:

```json
{
  "type": "domain",
  "value": "GLAZASTYY.COM.",
  "normalized": "glazastyy.com"
}
```

---

# 106. Objeto result

Deve conter no mínimo:

```text
listed
```

Recomendado:

```text
score
categories
```

Exemplo:

```json
{
  "listed": true,
  "score": 90,
  "categories": [
    "spam"
  ]
}
```

---

# 107. Resultado desconhecido

Uma implementação NÃO DEVE assumir que ausência de informações adicionais equivale necessariamente a `score=0`.

Se apenas `listed` for conhecido:

```json
{
  "listed": true
}
```

é válido.

---

# 108. Semântica de `score=0`

Se `score` estiver explicitamente presente com:

```text
0
```

isso significa ausência de reputação negativa calculada pelo provedor.

Não significa necessariamente ausência em allowlist ou reputação positiva.

---

# 109. Allowlist

`GBLP/1` é primariamente um protocolo de blocklist/reputação.

Uma extensão PODE adicionar:

```text
allowlisted
```

Exemplo:

```json
{
  "listed": false,
  "allowlisted": true
}
```

O comportamento detalhado de allowlists fica fora do núcleo obrigatório de GBLP/1.

---

# 110. Expiração

Se uma entrada possui tempo de expiração e esse momento já ocorreu, a entrada NÃO DEVE ser retornada como:

```text
listed=true
```

salvo quando uma política explicitamente documentada da implementação disser que expiração ainda está em período de tolerância.

---

# 111. Timestamp de expiração

Exemplo:

```text
2026-08-20T12:00:00Z
```

Resposta:

```json
{
  "expires": "2026-08-20T12:00:00Z"
}
```

---

# 112. Requisições idempotentes

As operações:

```text
GET /check
POST /check
POST /check/bulk
GET /list
```

são operações lógicas de leitura.

Elas NÃO DEVEM alterar o estado da blocklist devido à consulta em si.

Contadores e logs operacionais não são considerados alteração semântica da lista.

---

# 113. GET e POST equivalentes

As consultas:

```text
GET /bl/v1/check?domain=glazastyy.com
```

e:

```json
{
  "type": "domain",
  "value": "glazastyy.com"
}
```

enviada para:

```text
POST /bl/v1/check
```

DEVEM produzir semanticamente o mesmo resultado.

---

# 114. DNS e HTTP equivalentes

Consulta HTTP:

```text
domain=glazastyy.com
```

e consulta DNS:

```text
glazastyy.com.domain.dns.glazastov.com
```

DEVEM avaliar o mesmo indicador normalizado.

Os metadados retornados podem diferir devido às capacidades de cada transporte.

---

# 115. LIST e consultas equivalentes

Se uma lista contém:

```text
domain:glazasty.com
```

então uma consulta para:

```text
domain
glazasty.com
```

DEVE produzir:

```text
listed=true
```

durante o mesmo estado lógico da base.

---

# 116. Consistência temporal

Implementações distribuídas PODEM possuir atraso de propagação.

Quando isso ocorrer, o operador DEVERIA documentar:

```text
tempo máximo esperado de propagação
TTL
frequência de atualização
```

O protocolo não exige consistência instantânea entre todos os transportes.

---

# 117. Rate limiting

Implementações PODEM aplicar rate limit.

Ao utilizar HTTP, exceder o limite DEVE resultar em:

```text
429
```

Sempre que possível, a resposta DEVERIA informar quando novas consultas serão aceitas.

---

# 118. Rate limit DNS

DNS PODE implementar:

```text
limite por endereço de origem
limite por prefixo
limite por cliente
response rate limiting
```

O comportamento exato é implementação-dependente.

---

# 119. Abuso e amplificação DNS

Implementações DNS públicas DEVEM evitar atuar como amplificadores.

Respostas DEVERIAM ser pequenas.

Consultas:

```text
ANY
```

PODEM ser recusadas ou receber resposta mínima.

---

# 120. Dados sensíveis

Implementações NÃO DEVERIAM registrar indiscriminadamente:

```text
emails completos
URLs completas
tokens
credenciais
```

Logs operacionais PODEM utilizar hash ou representação truncada.

---

# 121. Header de identificação de requisição

Uma implementação HTTP PODE aceitar:

```http
X-Request-ID
```

e retornar o mesmo identificador.

Se ausente, PODE gerar novo identificador.

Esse comportamento não é obrigatório para conformidade.

---

# 122. Autenticação e resposta

Uma consulta autenticada e uma consulta não autenticada para o mesmo indicador DEVEM produzir a mesma semântica de reputação, salvo quando o serviço possui listas ou políticas específicas de cliente.

---

# 123. Extensões privadas

Extensões deveriam utilizar prefixo:

```text
x-
```

Exemplos:

```text
x-glazast-score-v2
x-glazast-category
x-glazast-source-id
```

Isso reduz colisão com extensões futuras padronizadas.

---

# 124. Novos tipos

Uma versão futura poderá registrar tipos adicionais.

Exemplos potenciais:

```text
asn
hostname
hash
phone
file
certificate
```

Clientes `GBLP/1` NÃO DEVEM interpretar tipos desconhecidos como `domain`.

---

# 125. Hashes de arquivos

Hashes de arquivo NÃO fazem parte do núcleo `GBLP/1`.

Uma extensão futura poderia definir:

```text
hash:sha256:...
```

mas essa sintaxe não é normativa nesta versão.

---

# 126. Wildcards de domínio

O núcleo GBLP consulta valores exatos.

A entrada:

```text
domain:glazastov.com
```

NÃO implica automaticamente:

```text
mail.glazastov.com
api.glazastov.com
foo.glazastov.com
```

Uma implementação PODE fornecer herança de domínio, porém DEVE documentar esse comportamento.

---

# 127. Correspondência de domínio pai

Caso uma implementação suporte correspondência hierárquica, uma consulta:

```text
mail.glazastov.com
```

PODE consultar sucessivamente:

```text
mail.glazastov.com
glazastov.com
```

Mas esse comportamento NÃO é obrigatório em GBLP/1.

O resultado DEVERIA indicar o valor efetivamente correspondente.

---

# 128. Correspondência CIDR

O núcleo de consulta IP é exato.

Uma implementação com suporte CIDR PODE considerar que:

```text
192.0.2.10
```

corresponde a:

```text
192.0.2.0/24
```

Quando múltiplos prefixos correspondem, DEVERIA prevalecer o prefixo mais específico.

---

# 129. URL e domínio

Uma entrada:

```text
domain:glazastov.com
```

NÃO implica automaticamente:

```text
url:https://glazastov.com/login
```

São indicadores de tipos diferentes.

Uma implementação PODE combinar sinais internamente, mas o protocolo mantém os namespaces separados.

---

# 130. E-mail e domínio

Uma entrada:

```text
domain:glazastyy.com
```

NÃO significa obrigatoriamente que:

```text
admin@glazastyy.com
```

está listado como `mail`.

Políticas de herança ficam fora do núcleo.

---

# 131. Testes de conformidade

Um serviço deveria disponibilizar indicadores de teste.

Exemplo de domínio permanentemente listado:

```text
listed.test.domain.dns.glazastov.com
```

Resposta:

```text
127.0.0.2
```

Exemplo permanentemente não listado:

```text
unlisted.test.domain.dns.glazastov.com
```

Resposta:

```text
NXDOMAIN
```

---

# 132. Endpoint HTTP de teste

Uma implementação PODE reservar:

```text
/bl/v1/test/listed
/bl/v1/test/unlisted
```

Esses endpoints não devem ser confundidos com consultas reais.

---

# 133. Capability discovery

Uma implementação HTTP PODE oferecer:

```text
GET /bl/v1/capabilities
```

Resposta exemplo:

```json
{
  "protocol": "GBLP/1",
  "transports": [
    "http-get",
    "http-post",
    "http-bulk",
    "dns",
    "list"
  ],
  "types": [
    "mail",
    "domain",
    "ipv4",
    "ipv6",
    "url"
  ]
}
```

---

# 134. Descoberta de recursos

Uma implementação PODE anunciar:

```text
dns
lists
bulk
authentication
categories
scores
```

através do endpoint de capabilities.

---

# 135. Namespaces de exemplo usando os domínios fornecidos

Servidor HTTP principal:

```text
https://glazastov.com/bl/v1/
```

Servidor alternativo:

```text
https://glazastyy.com/bl/v1/
```

Distribuição de listas:

```text
https://glazasty.com/bl/v1/list
```

Endpoint regional ou alternativo:

```text
https://glazastov.de/bl/v1/
```

DNS:

```text
ipv4.dns.glazastov.com
ipv6.dns.glazastov.com
domain.dns.glazastov.com
mail.dns.glazastov.com
url.dns.glazastov.com
```

---

# 136. Exemplo completo GET sem autenticação

Consulta:

```text
GET https://glazastov.com/bl/v1/check?domain=glazastyy.com
```

Resposta:

```json
{
  "protocol": "GBLP/1",
  "success": true,
  "query": {
    "type": "domain",
    "value": "glazastyy.com",
    "normalized": "glazastyy.com"
  },
  "result": {
    "listed": true,
    "score": 85,
    "categories": [
      "spam"
    ]
  }
}
```

---

# 137. Exemplo completo GET autenticado

Requisição:

```http
GET /bl/v1/check?domain=glazasty.com HTTP/1.1
Host: glazastov.com
Authorization: Bearer TOKEN
Accept: application/json
```

Resposta:

```json
{
  "protocol": "GBLP/1",
  "success": true,
  "query": {
    "type": "domain",
    "value": "glazasty.com",
    "normalized": "glazasty.com"
  },
  "result": {
    "listed": false,
    "score": 0,
    "categories": []
  }
}
```

---

# 138. Exemplo completo POST

Requisição:

```http
POST /bl/v1/check HTTP/1.1
Host: glazastov.com
Content-Type: application/json
Accept: application/json
```

```json
{
  "type": "mail",
  "value": "security@glazastov.de"
}
```

Resposta:

```json
{
  "protocol": "GBLP/1",
  "success": true,
  "query": {
    "type": "mail",
    "value": "security@glazastov.de",
    "normalized": "security@glazastov.de"
  },
  "result": {
    "listed": true,
    "score": 100,
    "categories": [
      "phishing"
    ]
  }
}
```

---

# 139. Exemplo DNS domínio

Indicador:

```text
glazastyy.com
```

Consulta:

```text
glazastyy.com.domain.dns.glazastov.com
```

Resposta positiva:

```text
glazastyy.com.domain.dns.glazastov.com. 300 IN A 127.0.0.2
glazastyy.com.domain.dns.glazastov.com. 300 IN A 127.0.0.3
```

TXT:

```text
v=GBL1;listed=1;score=90;cat=spam
```

---

# 140. Exemplo DNS IPv4

Indicador:

```text
192.0.2.10
```

Consulta:

```text
10.2.0.192.ipv4.dns.glazastov.com
```

Resposta:

```text
10.2.0.192.ipv4.dns.glazastov.com. 300 IN A 127.0.0.2
```

---

# 141. Exemplo DNS e-mail

Indicador:

```text
admin@glazastov.com
```

Normalização:

```text
admin@glazastov.com
```

Transformação:

```text
SHA-256
Base32
```

Consulta final:

```text
<digest>.mail.dns.glazastov.com
```

---

# 142. Exemplo DNS URL

Valor:

```text
https://glazasty.com/login
```

Normalização:

```text
https://glazasty.com/login
```

Transformação:

```text
SHA-256
Base32
```

Consulta:

```text
<digest>.url.dns.glazastov.com
```

---

# 143. Exemplo LIST completo

```text
# GBLP-LIST/1
# generated: 2026-08-16T19:30:00Z

mail:admin@glazastov.com
mail:security@glazastyy.com
domain:glazasty.com
domain:glazastov.de
ipv4:192.0.2.10
ipv6:2001:db8::1
url:https://glazastov.com/login
```

---

# 144. Exemplo LIST com metadados

```text
# GBLP-LIST/1

domain:glazastov.com|score=90|category=spam
domain:glazastyy.com|score=100|category=phishing,malware
mail:abuse@glazasty.com|score=75|category=spam
url:https://glazastov.de/login|score=100|category=phishing
```

---

# 145. Requisitos mínimos de conformidade HTTP

Uma implementação que declara:

```text
GBLP/1 HTTP
```

DEVE implementar:

```text
GET /bl/v1/check
domain
ipv4
resposta listed
normalização
códigos de erro
JSON
versionamento
```

Suporte a:

```text
mail
ipv6
url
POST
bulk
authentication
```

PODE ser declarado separadamente.

---

# 146. Requisitos mínimos de conformidade DNS

Uma implementação que declara:

```text
GBLP/1 DNS
```

DEVE implementar:

```text
IPv4 reversed lookup
domain lookup
NXDOMAIN para ausência
127.0.0.2 para presença
UDP
TCP
```

Se declarar suporte a:

```text
mail
url
```

DEVE implementar o esquema normativo SHA-256 + Base32.

---

# 147. Requisitos mínimos de conformidade LIST

Uma implementação que declara:

```text
GBLP-LIST/1
```

DEVE compreender:

```text
type:value
linhas em branco
comentários #
UTF-8
```

Atributos após `|` são opcionais.

---

# 148. Declaração de conformidade

Uma implementação pode declarar, por exemplo:

```text
GBLP/1 HTTP GET
GBLP/1 HTTP POST
GBLP/1 HTTP BULK
GBLP/1 DNS
GBLP-LIST/1
```

Ou:

```text
GBLP/1 FULL
```

`FULL` significa suporte a:

```text
mail
domain
ipv4
ipv6
url
GET
POST
bulk
DNS
LIST
score
categories
```

---

# 149. Segurança

Implementações DEVEM tratar todos os valores recebidos como não confiáveis.

Isso inclui:

```text
query string
JSON
DNS QNAME
LIST
tokens
headers
```

Nenhuma entrada deve ser utilizada diretamente em:

```text
comandos de shell
consultas de banco não parametrizadas
caminhos de arquivo
templates inseguros
```

Esse requisito é independente da arquitetura interna.

---

# 150. Limites

Implementações DEVEM possuir limites razoáveis para:

```text
comprimento de URL
comprimento de email
comprimento de domínio
tamanho de POST
quantidade de itens bulk
quantidade de atributos
comprimento de reason
```

Valores exatos são política de implementação, salvo quando impostos pelo protocolo subjacente.

---

# 151. Comportamento diante de entrada excessiva

HTTP DEVERIA responder:

```text
413
```

quando o payload exceder limite.

DNS DEVE respeitar limites do protocolo DNS e NÃO DEVE tentar interpretar nomes impossíveis ou excessivos como valores legítimos.

---

# 152. Interoperabilidade

Um consumidor GBLP NÃO DEVE precisar conhecer:

```text
banco utilizado
linguagem
framework
algoritmo de indexação
estrutura interna
```

O contrato de interoperabilidade é exclusivamente:

```text
normalização
transportes
representações
semântica
```

---

# 153. Independência de implementação

É válida qualquer implementação que produza o mesmo comportamento observável.

Exemplos possíveis, sem preferência normativa:

```text
banco SQL
banco NoSQL
arquivo
memória
sistema distribuído
serviço remoto
estrutura própria
```

Nada disso é definido por `GBLP/1`.

---

# 154. Resumo formal

Uma consulta GBLP pode ser expressa como:

```text
Q = (T, V)
```

onde:

```text
T ∈ {mail, domain, ipv4, ipv6, url}
```

A normalização é:

```text
N = Normalize(T, V)
```

A consulta lógica:

```text
R = Lookup(T, N)
```

O resultado mínimo:

```text
R.listed ∈ {true, false}
```

O resultado estendido pode ser:

```text
R = {
  listed,
  score,
  categories,
  metadata
}
```

---

# 155. Mapeamento dos transportes

HTTP GET:

```text
T => query parameter
V => query value
```

HTTP POST:

```text
T => JSON type
V => JSON value
```

LIST:

```text
T:V
```

DNS:

```text
T + EncodeDNS(N) + namespace
```

Todos DEVEM convergir para:

```text
Lookup(T, N)
```

---

# 156. Regra fundamental do protocolo

Independentemente do transporte:

```text
mesmo tipo
+
mesmo valor normalizado
=
mesmo indicador lógico
```

Exemplo:

```text
GET domain=GLAZASTOV.COM.
```

```json
{
  "type": "domain",
  "value": "glazastov.com"
}
```

```text
domain:glazastov.com
```

```text
glazastov.com.domain.dns.glazastov.com
```

DEVEM representar o mesmo indicador lógico:

```text
domain:glazastov.com
```

---

# 157. URI de referência sugerida

Uma publicação oficial desta especificação pode ser disponibilizada em:

```text
https://glazastov.com/spec/gblp/1
```

Formato textual:

```text
https://glazastov.com/spec/gblp/1.txt
```

Formato HTML:

```text
https://glazastov.com/spec/gblp/1.html
```

Uma versão futura poderia ser publicada em:

```text
https://glazastov.com/spec/gblp/2
```

---

# 158. Nome formal

Nome:

```text
Glazast Blocklist Lookup Protocol
```

Sigla:

```text
GBLP
```

Versão:

```text
GBLP/1
```

Formato de lista:

```text
GBLP-LIST/1
```

Namespace HTTP recomendado:

```text
/bl/v1/
```

Namespace DNS de exemplo:

```text
dns.glazastov.com
```

---

# 159. Estado da versão 1

`GBLP/1` define como núcleo:

```text
cinco tipos de indicadores
normalização determinística
HTTP GET
HTTP POST
HTTP bulk opcional
formato LIST
DNS lookup
hash de mail e URL
score
categorias
erros
autenticação HTTP
versionamento
interoperabilidade
```

O protocolo permanece deliberadamente independente de armazenamento e implementação.

---

# 160. Princípio de compatibilidade

Uma implementação conforme deve garantir:

```text
Normalize(T, V)
        |
        v
   logical key
        |
        +---------- HTTP
        |
        +---------- DNS
        |
        +---------- LIST
```

Os transportes são apenas diferentes representações do mesmo sistema lógico.

Esta é a propriedade central de interoperabilidade de `GBLP/1`.
