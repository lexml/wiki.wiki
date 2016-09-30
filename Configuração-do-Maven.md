### Acesso de um proxy socks:
`
export MAVEN_OPTS="-DsocksProxyHost=localhost -DsocksProxyPort=9090"
`

### Gerar _releases_

#### Configurar `settings.xml`

Entrar no seu profile do Github (https://github.com/settings/profile), clicar em _Applications_, e, em _Personal Access Tokens_, clicar em _Create new token_;
Adicionar _OAuth access token_ criado em `USER/.m2/settings.xml`:

```(xml)
      <servers>
        <server>
          <id>github</id>
          <username>YOUR_GITHUB_USER_NAME</username>
          <password>OAUTH_ACCESS_TOKEN</password>
        </server>
      </servers>
```

Referências: https://malalanayake.wordpress.com/2014/03/10/create-simple-maven-repository-on-github/

### Acesso de um proxy socks:

_Workaround_ necessário devido a um _bug_ no _maven-release-plugin_ para Git (http://www.shredzone.de/cilla/page/373/maven-release-plugin-and-git-fix.html):

`
export LANG=en_US
`

### Antes de fazer deploy

Por algum motivo, durante o `mvn release:prepare`, depois de digitar a senha do Git, o build trava. Uma solução alternativa é executar, antes do `release`, um `git push`.