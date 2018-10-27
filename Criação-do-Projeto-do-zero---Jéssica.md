Criar novo projeto react-native no MAC:

//Instalar a última versão do java se:
https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
# java -version
	java version "1.8.0_191"
	Java(TM) SE Runtime Environment (build 1.8.0_191-b12)
	Java HotSpot(TM) 64-Bit Server VM (build 25.191-b12, mixed mode)

//Instalar a última versão do node.js
# node -v
	v8.12.0


// Criar o app/código fonte
//...

https://facebook.github.io/react-native/docs/getting-started.html
// Criar váriaveis de ambiente: $ANDROID_HOME, $JAVA_HOME (IMPORTANTE: não criar como root)
	//Ir até a pasta do usuário logado no PC e ir até a pasta sdk do Android:
	# cd /Users/grupoflora/Library/Android/sdk/
	//Dentro da pasta sdk criar o arquivo a seguir:
	# nano .bash_profile
	//Com o código:
		export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk/Contents/Home/
		export ANDROID_HOME=/Users/grupoflora/Library/Android/sdk/
		export PATH=$PATH:$ANDROID_HOME/emulator
		export PATH=$PATH:$ANDROID_HOME/tools
		export PATH=$PATH:$ANDROID_HOME/tools/bin
		export PATH=$PATH:$ANDROID_HOME/tools/plataform-tools
	//Em seguida consolida as modificações com o comando:
	# source .bash_profile
	//Testar se está tudo ok:
	# echo $ANDROID_HOME //Deve retornar o q foi colocado no .bash_profile


//Instalar o Android Studio(Android) e/ou XCode (IPhone)
//...

//Verificando se está tudo ok com o ambiente
	# adb --version
		Android Debug Bridge version 1.0.40
		Version 4986621
		Installed as /Users/grupoflora/Library/Android/sdk//platform-tools/adb
	# emulator -list-avds //Deve retornar o emulator que está instalado
		Pixel_2_XL_API_24  //É possível criar pelo Android Studio novos emuladores
	//Para startar o emulador:
	$  emulator -avd Pixel_2_XL_API_24
		Your emulator is out of date, please update by launching Android Studio:
		 - Start Android Studio
		 - Select menu "Tools > Android > SDK Manager"
		 - Click "SDK Tools" tab
		 - Check "Android Emulator" checkbox
		 - Click "OK"

// Ir na pasta pra criar o projeto e criar:
	# cd /Applications/MAMP/htdocs/curso_react_native_renan_palin/projetos/series-react/series/
	# npm i -g react-native-cli
	# mkdir curso-react-native/
	# cd curso-react-native/
	# react-native init series
	# cd series/	
	# react-native run-android

/Applications/MAMP/htdocs/curso_react_native_renan_palin/projetos/series-react/series/

//Gerar o apk
	# ./gradlew assembleRelease

	//ERRO
		$ ./gradlew assembleRelease

		FAILURE: Build failed with an exception.

		* What went wrong:
		Could not resolve all files for configuration ':app:releaseCompileClasspath'.
		> Could not find support-vector-drawable.aar (com.android.support:support-vector-drawable:27.1.1).
		  Searched in the following locations:
		      https://jcenter.bintray.com/com/android/support/support-vector-drawable/27.1.1/support-vector-drawable-27.1.1.aar

		* Try:
		Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

		* Get more help at https://help.gradle.org

		BUILD FAILED in 2s
		1 actionable task: 1 executed
	//SOLUÇÃO
		Go to android/build.gradle, then move google() to the top, and finally it works! Thx a lot
		$ ./gradlew clean
		$ ./gradlew assembleRelease

Limpando projeto: (necessário para corrigir alguns erros) 
		watchman watch-del-all
		 rm -rf node_modules && npm install
		 rm -rf /tmp/metro-bundler-cache-*
		rm -rf /tmp/haste-map-react-native-packager-*