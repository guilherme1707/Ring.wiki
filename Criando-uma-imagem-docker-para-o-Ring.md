Atualmente é cada vez mais comum ouvirmos falar sobre [microserviços e como o uso de containers](https://www.eveo.com.br/blog/containers-microservicos-docker/) está fortemente ligado a implementação dessa arquitetura modular. Pensando nisso, não podia deixar de fora a possibilidade de executar essa aplicação dentro de um container. Nesse artigo vou mostar de forma bem breve como gerar sua própria imagem da aplicação.

## DockerFile

Após ter compilado a aplicação usando o Netbeans ou o comando `mvn package` e gerado o arquivo **ring.war**, basta apenas construir a imagem usando o arquivo dockerfile que está no projeto nomeado como `ring.dockerfile`.
Para usar o dockerfile disponível no projeto é esperado que o arquivo compilado **ring.war** esteja dentro da pasta **target**, caso não esteja será necessário alterar o caminho de origem especificado em `ring.dockerfile`. Nesse artigo vamos assumir que o compilado está na pasta **target** do projeto.
O conteúdo do arquivo `ring.dockerfile` é o mostrado abaixo:

```dockerfile
FROM tomcat
MAINTAINER Guilherme Oliveira Fonseca de Almeida
COPY target/ring.war /usr/local/tomcat/webapps/
WORKDIR /usr/local/tomcat/
RUN mkdir -p ~/.ring/;mkdir -p ~/tmp_files/ring/
EXPOSE 8080
```

#### Explicando o DockerFile

- **FROM tomcat:** identifica que nossa imagem será criada com base em outra imagem, no nosso caso com base na imagem do tomcat, que é a plataforma que o Ring é executado.
- **MAINTAINER:** identifica a entidade responsável pelo suporte e manutenção da imagem.
- **COPY:** esse comando recebe dois argumentos, identifica quais arquivos devem ser copiados para a imagem e qual o path os arquivos devem ser colocados. Vamos copiar o arquivo compilado **ring.war** que está na pasta **target** para a o caminho `/usr/local/tomcat/webapps/` da imagem, que representa a pasta do tomcat onde deve conter os arquivos `.war` das aplicações. Referencie a imagem do [tomcat](https://hub.docker.com/_/tomcat) para mais informações.
- **WORKDIR:** caso você precisei acessar o container em execução para manunteção ou qualquer outra coisa, você será levado inicialmente para a o diretório defindo em **WORKDIR**
- **RUN:** recebe como parâmetro os comandos que devem ser executados quando a imagem está sendo construída. Os comandos apresentados nesse dockerfile são referentes os descritos na documentação do projeto durante o processo de instalação. É importante se atentar ao diretório `~/.ring/`
- **EXPOSE** identifica os números das portas devem estar disponíveis quando o container for criado em cima da imagem. Como estamos baseado em tomcat a porta disponível será a 8080

## Construindo a imagem

para construírmos a imagem basta executar o comando `docker build` como mostrado no exemplo abaixo:

```shell
docker build -f ring.dockerfile -t ${NOME_CRIADOR}/ring .
```

Nesse comando passamos a flag `-f` para identificar qual arquivo dockerfile deve ser lido na connstrução da imagem, a falg `-t` para identificar o nome da imagem seguindo o padrão ${NOME_CRIADOR}/${NOME_IMAGEM} (a minha imagem por exemplo eu criei com o nome `guilherme/ring`), e o ultimo parâmetro identifica qual o diretório em que está o arquivo dockerfile que no caso é o diretório autal representado pelo `.` (ponto), no mesmo diretório em que está a pasta **target**.

Feito isso você será capaz de encontrar a imagem criada listando todas suas imagens com o comando:

```shell
docker images
```

## Criando um container a partir da nova imagem

> Vamos supor que você criou a imagem com o nome `teste/ring`

Para criar um container podemos usar o comando abaixo:

```shell
docker create --name ring -p 80:8080 -v "${PWD}":"/root/.ring/" teste/ring
```
Com o comando acima estamos:
- criando um container nomeado como **ring** para facilitar a identificação
- (opcional) ligando a porta 80 da máquina na porta 8080 do container para dessa forma você poder acessar a aplicação através do localhost e não precisar referenciar o ip do container criado, e também deixando disponível para outras máquinas na rede acessar.
- definindo um volume para armazenar o arquivo de configuração `ring.properties`. O diretório da sua máquina atrelado ao diretório do container deve conter o arquivo de configuração explicação na documentação do projeto para o funcionamento correto da aplicação. Desse forma você pode fazer alterações no arquivo **.properties** sem acessar o container diretamente e sem correr o risco de perder o arquivo caso o container seja destruido


Após o container criado, com o arquivo `ring.properties` devidamente configurada e o banco de dados em execução, basta apenas iniciar o container com a aplicação:

```shell
docker start ring
```

E então você será capaz de acessar a aplicação. Se seu container foi criado como no exemplo, basta ir em seu navegador e digitar `localhost/ring`.
Caso não tenha referenciado uma porta ao seu container vc pode usar o comando abaixo pra encontrar o ip do container:

```shell
docker inspect ring | grep -i 'ipaddress'
```

E então acessar a aplicação digitando em seu navegador `${IP_ENCONTRADO}:8080/ring`.

## Conclusão

Caso precise acessar o tomcat pegar alguma informação de log para entender algum problema, basta acessar o container em execução como no comando abaixo:

```shell
docker exec -it ring bash
```

Esse comando vai te conectar com o terminal do container e você poderá econtrar todas as pastas de configuração do tomcat.