# ERRO 1:

### iMac-de-Grupo-Jessica:android root# ./gradlew assembleRelease
Starting a Gradle Daemon, 1 incompatible and 1 stopped Daemons could not be reused, use --status for details

**FAILURE: Build failed with an exception.**

* What went wrong:
A problem occurred configuring project ':app'.
> SDK location not found. Define location with sdk.dir in the local.properties file or with an ANDROID_HOME environment variable.

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

**BUILD FAILED in 22s**

## SOLUÇÃO:

[Getting Started - React Native - Facebook](https://facebook.github.io/react-native/docs/getting-started.html)

        // Criar váriaveis de ambiente: $ANDROID_HOME, $JAVA_HOME (IMPORTANTE: não criar como root)
	//Ir até a pasta do usuário logado no PC e ir até a pasta sdk do Android:
	# cd /Users/grupoflora/Library/Android/sdk/

	//Dentro da pasta sdk criar o arquivo a seguir:
	# nano .bash_profile
	//Com o código:
		`export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_191.jdk/Contents/Home/`
		`export ANDROID_HOME=/Users/grupoflora/Library/Android/sdk/`
		`export PATH=$PATH:$ANDROID_HOME/emulator`
		`export PATH=$PATH:$ANDROID_HOME/tools`
		`export PATH=$PATH:$ANDROID_HOME/tools/bin`
		`export PATH=$PATH:$ANDROID_HOME/tools/plataform-tools`
	//Em seguida consolida as modificações com o comando:
	# source .bash_profile
	//Testar se está tudo ok:
	# echo $ANDROID_HOME //Deve retornar o q foi colocado no .bash_profile