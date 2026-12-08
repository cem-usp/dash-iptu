# DashBoard IPTU de São Paulo

Repositório para criação e desenvolvimento da prova de conceito do uso do Dash com Vaex para criação de DashBoards / Infográficos com a base de dados de IPTU de São Paulo

## Motivação

A base de dados de IPTU disponibilizada pela Prefeitura de São Paulo, apesar de possuir enorme potencial para leituras das dinâmicas da cidade pode apresentar desafios para a maioria das pessoas por sua quantidade de registros e atributos. Para a série histórica são mais de 83 milhões de registros com 17 dimensões/atributos. Havendo uma maneira de sintetizar, filtrar e agregar dados de maneira mais simples e rápida, muito provavelmente o acesso à essa informação seria disseminada de forma mais democrática e ampla e com muito menos restrições.

## Objetivo

Portanto o objetivo desse repositório é estudar as possibilidade e desenvolver um 'DashBoard' ou Infográfico interativo para facilitar e ampliar o uso dos dados do IPTU da cidade de São Paulo e assim contribuir para uma cultura de transparência ativa e disseminação de uso dos dados abertos como ferramenta essencial para o exerício da cidadania.

## Materiais e Métodos

Os dados de IPTU estão disponíveis para acesso público pelo portal GeoSampa. Para torná-los mais eficiente computacionalmente eles foram convertidos para formato HDF5 e disponibilizados no [Kaggle](https://www.kaggle.com/datasets/andasampa/iptu-sao-paulo) para todos os exercícios desde 1995. Desssa maneira então é possivel estabelecer uma dimensão cronológica desses dados cadastrais, atualizados anualmente. Além dos atributos disponibilizados, é possível espacializar os dados, seja através do lote, da quadra fiscal ou mesmo do endereço (que não foi realizado nesse desenvolvimento). A espacialização do dado cadastral do IPTU possibilita  a agregação da informação por diversas divisões territoriais ou geográficas.

A premissa é que os dados do IPTU possam ser organizados, visualizados e analisados em 3 dimensões ou perspectivas: A cronológica anual, a dimensão espacial com diversas agregações até a escala do lote, e as dimensões de atributos cadastrais a partir das dimensões espaciais e cronológicas. 

Para a dimensão cronológica existe a possibilidade de filtragem e agrupamento por faixas de anos para análises como variações e dinâmicas temporais. Para as dimensões espaciais é possível filtrar e agrupar por diversos arranjos, sejam eles: políticos administrativos, como distritos e sub-prefeituras, sejam cadastrais, fiscais e legais como setor fiscal, Leis de Zoneamento, macro-áreas, ZEIS, ou mesmo logradouro e ainda agragações com arranjos para finalidades analíticas específicas, como Zona de Origem-destino.

Para as dimensões cadastrais, são calculados os índices urbanísticos de Taxa de Ocupação (TO) e Coeficiente de Aproveitamento (CA), assim como os devidos agrupamentos nos campos de categoriais, como uso e tipo de imóvel. 

Os processamentos ficarão à disposição em Notebooks escritos em Python utilizando as bibliotecas: Numpy, Pandas, GeoPandas, Vaex e o DashBoard será gerado utilizando a bilioteca Dash/Plotly

## Procedimento de atualização anual

Anualmente os dados de IPTU são atualizados pela Secretaria da Fazenda e deve-se atualizar os dados desse repositório pelo seguinte procedimento

- Download do IPTU para a pasta apropriada `data\IPTU_{ano}\`
- Conversão para formato HDF5, usando o script `iptus-de-sao-paulo-para-hdf5.ipynb`
- Reprocessamento dos dados `14 - Preparando dados do IPTU recorrente.ipynb`
- Download dos lotes fiscais atualizado
- Atualizando IPTU `15 - Atualizando IPTU-anualmente.ipynb`, para gerar os arquivos de lotes atualizados

## Docker

Para subir uma versão do Dash utilize o Docker:

```
docker build -t dash-iptu .
docker run -p 127.0.0.1:8050:8050 -v /home/ubuntu/dash-iptu:/opt/app -d --restart unless-stopped --name dash-iptu dash-iptu
```

A porta 8050 fica acessível apenas dentro da VM (`127.0.0.1`); o acesso externo é feito pelo domínio, através do proxy reverso descrito abaixo. Para testar localmente fora da VM, use `-p 8050:8050`.

## Domínio e HTTPS (proxy reverso com Caddy)

O domínio `dashiptu.centrodametropole.fflch.usp.br` (e `www.`) aponta para o IP público da VM (200.144.244.157), concedido pela FFLCH em [dns.fflch.usp.br](https://dns.fflch.usp.br/domains). Como o DNS não indica porta, o [Caddy](https://caddyserver.com/) escuta nas portas 80/443 e repassa as requisições para o container na 8050, emitindo e renovando automaticamente o certificado HTTPS da Let's Encrypt.

Instalação na VM (Ubuntu 24.04):

```
sudo apt install -y caddy
```

`/etc/caddy/Caddyfile`:

```
{
	admin 127.0.0.1:2019
	cert_issuer acme
}

dashiptu.centrodametropole.fflch.usp.br, www.dashiptu.centrodametropole.fflch.usp.br {
	reverse_proxy 127.0.0.1:8050
}
```

- `cert_issuer acme`: usa apenas a Let's Encrypt. A versão do Caddy no apt tenta o ZeroSSL como alternativa, que falha (`caddy_legacy_user_removed`).
- `admin 127.0.0.1:2019`: evita que o Caddy precise do DNS local para iniciar (resolver `localhost`).

Para que o Caddy volte sozinho se falhar ao iniciar (por exemplo, quando a atualização automática do Ubuntu reinicia serviços ao mesmo tempo), crie `/etc/systemd/system/caddy.service.d/restart.conf`:

```
[Unit]
StartLimitIntervalSec=0

[Service]
Restart=on-failure
RestartSec=5s
```

E aplique:

```
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl daemon-reload
sudo systemctl restart caddy
sudo journalctl -u caddy -n 50 --no-pager   # acompanhar a emissão do certificado
```

No painel da nuvem, a VM precisa de regras de **Firewall** (origem `0.0.0.0/0`, TCP) e de **Port Forwarding** para as portas **80** e **443**. A origem deve ser qualquer uma, pois a Let's Encrypt valida o domínio a partir de servidores fora da USP. A porta 8050 não precisa mais estar aberta.

Problemas comuns na emissão do certificado (`journalctl -u caddy`):

- `NXDOMAIN`: o domínio ainda não é visível fora da USP. Dentro da rede USP ele resolve antes; confira com `dig @8.8.8.8 dashiptu.centrodametropole.fflch.usp.br`. Não é preciso fazer nada: o Caddy tenta de novo sozinho.
- `timeout` / `connection refused`: as portas 80/443 estão bloqueadas no painel da nuvem.

## Máquina Virtual

Para subir uma versão do Dash na máquina virtual, rode o seguinte comando no Git Bash, no caminho C:\Users\9837292\Documents\GitHub:

```
scp -r -P [Porta para acesso SSH] dash-iptu ubuntu@[Endereço IP da VM]:~
```

Depois, acesse a VM:

```
ssh ubuntu@[Endereço IP da VM] -p [Porta para acesso SSH]
```

E rode os comandos para subir o container Docker

## Resultados

Ambiente de testes disponível em [https://dashiptu.centrodametropole.fflch.usp.br]
