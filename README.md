# PayZu Pix para PHP

SDK oficial em PHP da [API PayZu Pix](https://docs.payzu.com.br/sdks/pix).

IA: leia o [AGENTS.md](https://github.com/PayZuAI/payzu-php/blob/main/AGENTS.md).

## Instalar

```bash
composer require payzu/pix
```

PHP 8.1 ou mais novo.

## Primeira cobrança

Gere o token em [Desenvolvedores › Credenciais](https://web.payzu.com.br/developers/credentials), com **Sandbox** selecionado, e guarde-o na variável de ambiente `PAYZU_TOKEN`.

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use PayZu\Pix\Api\PixOperationsApi;
use PayZu\Pix\Configuration;
use PayZu\Pix\Model\PostPixRequest;

$configuration = (new Configuration())
    ->setHost('https://api.pix.sandbox.payzu.dev/v1')
    ->setAccessToken(getenv('PAYZU_TOKEN'));

$pix = new PixOperationsApi(new GuzzleHttp\Client(), $configuration);
$charge = $pix->postPix(new PostPixRequest(['amount' => 10, 'client_reference' => 'pedido-1234']));

echo $charge->getId(), ' ', $charge->getQrCodeText(), PHP_EOL;
```

Cada pedido tem o seu `client_reference`. Para repetir uma chamada que caiu, mande o mesmo valor.

Em produção, troque o endereço por `https://api.pix.payzu.com.br/v1` e use um token de produção.

## Mais

- [Classes e métodos](https://github.com/payzu/payzu-pix-php#api-endpoints)
- [Notas de cada versão](https://github.com/payzu/payzu-pix-php/releases)
- [Documentação](https://docs.payzu.com.br/sdks/pix)

O Packagist lê este repositório. O código de cada versão está na tag dela, e a `main` não acompanha as versões.
