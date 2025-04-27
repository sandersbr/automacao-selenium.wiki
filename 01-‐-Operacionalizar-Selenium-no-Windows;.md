conteúdo: ✔
\
Fortaleza, segunda-feira, 21 de abril de 2025

----

**Nosso ambiente:**
* Maquina Virtual: VM Oracle;
* Sistema Operacional: Windows 11;
* Java: jdk-21.0.3_windows-x64_bin;
* Maven: apache-maven-3.9.9-bin.zip;
* Configurar as variáveis de ambiente do Windows;
* Web Browser: Google Chrome;
* Driver: Chromedriver;
* Eclipse IDE;
* Criar um projeto maven;
* POM.xml;
* Criar uma Classe java para executar o teste selenium:
* Editar nosso primeiro código da nossa classe java;


***



 
* ##### Maquina Virtual: VM Oracle:
  Requisito:
  >  Abrir o Gerenciador de Tarefas (Ctrl + Shift + Esc) e ir à guia Desempenho, onde encontrará a informação virtualização habilitado. 
  >  <br> Também é possível verificar no BIOS ou UEFI do seu computador, procurando por opções como "VT-x", "AMD-V" ou "Tecnologia de Virtualização".
  >  <br> https://www.oracle.com/br/virtualization/technologies/vm/downloads/virtualbox-downloads.html
  >  <br> https://download.virtualbox.org/virtualbox/7.1.6/VirtualBox-7.1.6-167084-Win.exe

* ##### Sistema Operacional: Windows 11:
  Requisito:
  >  Para simular outro sistema operacional no navegador, você pode usar a ferramenta de inspeção de elementos (Developer Tools) do navegador, acessando o menu "User Agent". Lá, você pode selecionar um perfil de User Agent que corresponde a um sistema operacional diferente, fazendo com que o site interprete sua solicitação como se viera de um dispositivo com esse SO. 
  >  <br> <br> Como fazer no Chrome:
  >  <br> <br> 1. Acessar as ferramentas de desenvolvedor:
Clique com o botão direito do mouse em qualquer área do navegador e selecione "Inspeccionar" (ou "Inspeccionar Elemento", dependendo da versão do Chrome). Alternativamente, você pode pressionar F12 no teclado.
  >  <br> <br> 2. Abrir o menu "User Agent": No painel que aparece, vá para a aba "Console" (se estiver no Chrome). Clique no botão "Network". Clique no botão "User Agent".
  >  <br> <br> 3. Escolher um perfil: No menu suspenso "User Agent", você encontrará várias opções, como "Chrome (Windows)", "Chrome (iOS)", "Firefox (Windows)", etc. Selecione o perfil que corresponde ao sistema operacional que você quer simular.
  >  <br> <br> 4. Verificar o resultado: A página que você está a visualizar deve agora ser carregada com as características do sistema operacional que você simulou. 

* ##### Java: jdk-21.0.3_windows-x64_bin:
  Requisito:
  >  Link para download para o sistema operacional Windows: https://download.oracle.com/java/24/latest/jdk-24_windows-x64_bin.exe
  >  <br> Baixe e execute para iniciar o processo de instalação.
  >  <br> A instalação normalmente ocorrerá no C:\Program Files\Java\jdk-21

* ##### Maven: apache-maven-3.9.9-bin.zip:
  Requisito:
  > https://maven.apache.org/install.html
  >  <br> Link para download: https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip
  >  <br> Extraia, colete a pasta apache-maven-3.9.9, vá no disco C crie a pasta maven, e dentro dela cole a pasta
  >  <br> abra a pasta apache-maven-3.9.9, entra abra a pasta bin, e copie o caminho pois será necessário para incluir no path das variáveis de ambientes do windows.

* ##### Configurar as variáveis de ambiente do Windows
  Requisito:
  > Acessar as variáveis de ambiente (Environment variable) do windows
  >  <br> <br> MAVEN - Definir a pasta bin do maven no path das variáveis de sistema ou nas variáveis de usuário
  >  <br> 
  >  <br> janela propriedades do sistema, botão variáveis de ambiente (environment variable), 
  >  <br> janela variáveis de ambiente (environment variable), seção variaveis de sistema, clique na variável Path, botão editar
  >  <br> janela editar variável de ambiente, botão novo, adicione o caminho da pasta bin do maven (exemplo: C:\maven\apache-3.9.9\bin), botão ok.
  >  <br> verifique se deu certo clicando na variavel path e depois no botão editar
  >  <br> <br> Observação: se você não tiver permissão para incluir nas variáveis de sistema, você pode incluir no path das variáveis de usuário.
  >  <br> <br> JAVA - Definir/Criar a variavel JAVA_HOME 
  >  <br> 
  >  <br> janela propriedades do sistema, botão variáveis de ambiente (environment variable), 
  >  <br> janela variáveis de ambiente (environment variable), seção variaveis de sistema, clique na variável Path, botão novo
  >  <br> janela nova variável de sistema, no campo nome da variável escreva JAVA_HOME, tem que ser desse jeito em caixa alta, no campo valor da variável você coloca o caminho da pasta da pasta jdk21 do java que foi instalado (exemplo: C:\Program File\Java\jdk-21), botão ok. ok ok.
  >  <br> <br> Para verificar/garantir que está tudo funcionando corretamente.
  >  <br> abra o cmd e digite o comando java -version 
  >  <br> abra o cmd e digite o comando mvn --version ou mvn -v

* ##### web browser: Google Chrome;
  Requisito:
  >  Link para download do browser Google Chrome  e verificar a versão compatível com o driver https://googlechromelabs.github.io/chrome-for-testing/

* ##### Chrome Driver;
  Requisito:
  >  Link para download do driver do Chrome Driver compatível com a versão do browser do Google Chrome https://googlechromelabs.github.io/chrome-for-testing/
  >  <br> Extrair, copiar o exe e adicionar ao projeto maven que será criado a partir do eclipse.
  >  <br> <br> Sugestão: com o botão direito do mouse clique no projeto que foi criado no eclipse, new(novo), folfer(pasta/diretório), nomeie para driver, botão Finish. A pasta será exibida na árvore do Package Eexplorer, clique com o botão direito do mouse, Paste(colar(ctrl+v))
  >  <br> Por fim, você colocou o chromedriver.exe dentro do seu projeto.

* ##### Eclipse IDE;
  Requisito:
  >  Link para download do executável/instalador do eclipse para o Windows: https://www.eclipse.org/downloads/download.php?file=/oomph/epp/2025-03/R/eclipse-inst-jre-win64.exe

* ##### Criar um projeto maven;
  Requisito:
  >  abra o eclipse, file, new, maven project, marcar create a simple project, next, Group id (PrimeiroProjetoSelenium), Artifact id (PrimeiroProjetoSelenium), finish, aguarde... projeto configurado

* ##### POM.xml;
  Requisito:
  > no site de pesquisa pesquise selenium maven
  > <br> selenium java, versão mais atual
  > <br> aba maven, copia o conteúdo xml
  > <br> vai para o arquivo pom.xml
  > <br> abaixo da tag </version> crie as tags <dependencies></dependencies> e cole dentro dela o conteúdo xml que você copiou do site do maven
  > <br> é para ficar conforme o exemplo abaixo:

  > ~~~xml
  ><project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  >   <modelVersion>4.0.0</modelVersion>
  >   <groupId>PrimeiroProjetoSelenium</groupId>
  >   <artifactId>PrimeiroProjetoSelenium</artifactId>
  >   <version>0.0.1-SNAPSHOT</version>
  > 
  > <dependencies>
  > 	  <!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
  >     <dependency>
  >         <groupId>org.seleniumhq.selenium</groupId>
  >         <artifactId>selenium-java</artifactId>
  >         <version>4.31.0</version>
  >     </dependency>
  >  </dependencies>
  > 
  ></project>
  > ~~~
  > <br> DICA: crl+A, ctrl+shift+F salve irá organizar a indentação.
  > <br> ctrl+S salva, irá baixar as bibliotecas do selenium

* ##### Classe java para executar o teste selenium:
  Requisito:
  >  com o eclipse aberto no projeto, 
  >  vá para:  src/test/java
  >  botão direito do mouse, new, class,
  >  janela New Java Class
  >  nome: exemplo: TestSelenium
  >  Finish
  >  Então será criado o arquivo TestSelenium.java contendo a estrutura inicial da class publica
  > ~~~java
  > public class Selenium {
  >
  > }
  > ~~~

* ##### Editar nosso primeiro código da nossa classe java
  Requisito:
  > 1. criar o método Main;
  > 2. criar import;
  > 3. criar um apontamento para o Webdriver;
  > 

  > ~~~java
  > import org.openqa.selenium.*;
  > import org.openqa.selenium.chrome.ChromeDriver;
  > 
  > 
  > public class TestSelenium {
  > 	
  > 	public static void main(String[] args) {
  > 		
  > 		String chromeDriver = "driver/chromedriver.exe";
  > 		System.setProperty("webdriver.chrome.driver", chromeDriver);
  > 		
  > 		ChromeDriver selenium = new ChromeDriver();
  > 		selenium.get("https://www.mestre-qa.com");
  > 		selenium.close();
  > 	}
  > 
  > }
  > 
  > ~~~



***

* ##### Fonte: 
https://youtu.be/TVIeXln6xX8