Welcome to the series-react-native wiki!

# **Gerar Chave APK **
**Fonte:** https://facebook.github.io/react-native/docs/signed-apk-android.html

### - Generating a signing key
	my-release-key.keystore

	Este comando solicita senhas para o armazenamento de chaves e a chave e para os campos de nome distinto de sua chave. Em seguida, gera o armazenamento de chaves como um arquivo chamado my-release-key.keystore.

	O armazenamento de chaves contém uma chave única, válida para 10000 dias. O alias é um nome que você usará posteriormente ao assinar seu aplicativo, então lembre-se de tomar nota do alias.

	No Mac, se não tem certeza onde é a pasta bin do jdk, em seguida, execute o seguinte comando para encontrá-lo:

	`$ /usr/libexec/java_home`
	`/Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk/Contents/Home`
	`$ cd /Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk/Contents/Home`
	`$ sudo keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`
		`g09huntf`

### - Configurando o gradle variáveis
	1. Coloque o arquivo do my-release-key.keystore sob o diretório android/app em sua pasta de projeto.
		`$ sudo  mv my-release-key.keystore /Applications/MAMP/htdocs/react-native/ses/android/app/`
	2. Edite o arquivo ~/.gradle/gradle.properties ou android/gradle.propertiese adicione o seguinte (substituir ***** com a senha correta keystore, alias e a senha da chave)
		`MYAPP_RELEASE_STORE_FILE=my-release-key.keystore`
		`MYAPP_RELEASE_KEY_ALIAS=my-key-alias`
		`MYAPP_RELEASE_STORE_PASSWORD=g09huntf`
		`MYAPP_RELEASE_KEY_PASSWORD=g09huntf`

### - Adding signing config to your app's gradle config
	1.Edit the file android/app/build.gradle in your project folder, and add the signing config.
		`...`
		`android {`
		    `...`
		    `defaultConfig { ... }`
		    `signingConfigs {`
		        `release {`
		            `if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) {`
		                `storeFile file(MYAPP_RELEASE_STORE_FILE)`
		                `storePassword MYAPP_RELEASE_STORE_PASSWORD`
		                `keyAlias MYAPP_RELEASE_KEY_ALIAS`
		                `keyPassword MYAPP_RELEASE_KEY_PASSWORD`
		            `}`
		        `}`
		    `}`
		    `buildTypes {`
		        `release {`
		            `...`
		            `signingConfig signingConfigs.release`
		        `}`
		    `}`
		`}`
		`...`

### - Gerando o lançamento APK

	Basta executar o seguinte em um terminal:

	`$ cd android`
	`$ ./gradlew assembleRelease`

