# Instalação do LUX

## Pré-requisitos

* qualquer servidor HTTPD, por exemplo: Apache HTTPD Server
* PHP script engine, provido de PDO para SQLite 3.7.13 ou mais recente
* qualquer navegador da web aderente aos padrões HTML5 + CSS3 + ECMAScript5

Sugestão: Instale o [XAMPP](https://sourceforge.net/projects/xampp/)

## Instalação de facto

Satisfeitos os pré-requisitos, basta baixar o pacote do projeto e extrair seu conteúdo num subdiretório do diretório raiz (_para atendimento local_) do servidor HTTPD. Por exemplo, se usa o XAMPP sob Windows, então extraia o conteúdo do pacote baixado em:

**`C:\xampp\htdocs\lux`**

Finalmente, digite o endereço de alguma página (UI) do LUX na barra de endereços do navegador, por exemplo:

**`http://localhost/lux/atendimento.html`**

<img src="https://github.com/dekassegui/lux/blob/dekassegui-raw/atendimento.png" alt="UI de atendimento" width="640" height="466" title="visualização da UI de atendimento" vspace="20" hspace="100">

Todo arquivo com extensão **`.html`** corresponde a alguma UI do LUX e recomendamos que adicione os endereços das páginas aos _Favoritos_ do seu navegador.

### Instalação no Linux

1. Baixe e instale os pacotes do aplicativo servidor HTTPD + PHP + PDO SQLite diretamente do repositório da tua distribuição e configure o servidor se necessário. Para instalar o Apache e PHP no Debian ou Ubuntu por exemplo:  
**`sudo apt-get install apache2 php5`**
2. Crie **link simbólico** do diretório do LUX no _DocumetRoot_ declarado na configuração do aplicativo servidor, por exemplo:  
**`sudo ln -s ~/diretorio_LUX/ /var/www/lux/`**
3. Modifique o **owner** do subdiretório **_datum/_** do LUX:  
**`sudo chown www-data:seu_username datum`**
4. Modifique o **owner** dos arquivos do DB, armazenados em **_datum/_** :  
**`sudo chown www-data:seu_username datum/*.sqlite`**

As recomendações acima não são exclusivas para o LUX e valem para qualquer web-app com funcionamento local.

Se o teu servidor HTTPD não for o Apache, consulte o manual do aplicativo para garantir que os módulos do PHP estarão disponíveis a tempo de atendimento. O LighTTPD por exemplo, precisa de configuração explícita desses módulos, portanto siga a recomendação.

Sugestão: Instale NGINX + PHP conforme descrito em [How To Install Linux, Nginx, MySQL, PHP (LEMP) Stack on Debian 7](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-debian-7). A combinação tem baixo "overhead" com excelente desempenho e é fácil de configurar.