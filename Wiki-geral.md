Esta página contém informações gerais pertinentes a todos os projetos Lexml disponibilizados no Github.

# Configuração do Git

1. Baixar o Git: http://git-scm.com/
2. Para que o Terminal não exija a senha sempre que um comando `git` for executado:
`
git config credential.helper 'cache --timeout=3600'
git push
`

# Configurações do Maven

## Acesso de um proxy socks:
`
export MAVEN_OPTS="-DsocksProxyHost=localhost -DsocksProxyPort=9090"
`

## Gerar _releases_

### Configurar `settings.xml`

Entrar no seu profile do Github (https://github.com/settings/profile), clicar em _Applications_, e, em _Personal Access Tokens_, clicar em _Create new token_;
Adicionar _OAuth access token_ criado em `USER/.m2/settings.xml`:

`      <servers>
        <server>
          <id>github</id>
          <password>OAUTH_ACCESS_TOKEN</password>
        </server>
      </servers>
`

## Acesso de um proxy socks:

_Workaround_ necessário devido a um _bug_ no _maven-release-plugin_ para Git (http://www.shredzone.de/cilla/page/373/maven-release-plugin-and-git-fix.html):

`
export LANG=en_US
`

# Réplica de todos os projetos do lexml

`
 #!/bin/bash
wget -q -O - 'https://api.github.com/users/lexml/repos'  | jq -r  ".[].clone_url" | sed -e 's#\(.*/\(.*\)\.git\)# if [ -d \2 ]; then cd \2 ; git pull ; cd .. ; else git clone \1 \2; fi #g' | bash
`