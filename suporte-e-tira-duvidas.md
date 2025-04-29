
```java
		System.setProperty("webdriver.chromedriver.driver", "C:/driver/chromedriver.exe");
		
		/*
		 * 
		 * FALHA:
		 * java.lang.IllegalStateException: The path to the driver executable must be set by the webdriver.chrome.driver system property; for more information, see https://github.com/SeleniumHQ/selenium/wiki/ChromeDriver. The latest version can be downloaded from http://chromedriver.storage.googleapis.com/index.html
		 * 
		 * PRE-REQUISITO:
		 * 
		 * O caminho para o executável do driver deve ser definido pela propriedade do sistema webdriver.chrome.driver; 
		 * para obter mais informações, consulte https://github.com/SeleniumHQ/selenium/wiki/ChromeDriver.
		 * 
		 * Para ver quais diretórios já estão no PATH, abra um prompt de comando e execute:
		 * 
		 * echo %PATH%
		 * Se o local do driver ainda não estiver em um diretório listado, você poderá adicionar um novo diretório ao PATH:
		 * 
		 * setx PATH "%PATH%;C:\WebDriver\bin"
		 * 
		 * Você pode testar se ele foi adicionado corretamente verificando a versão do driver:
		 * 
		 * chromedriver.exe --version
		 * 
		 * O download da versão mais recente pode ser feito em http://chromedriver.storage.googleapis.com/index.html
		 */
```