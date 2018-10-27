        Seção 2: ES6 (ECMAScript-javascript modules system) (versão mais recente do js)
	Tipos de Módulos:
	- AMD (definição de módulo assincrono)
		Sintax:
			define(['./lib/jquery.js'], function($){ //recebe 2 parametros(array
				$.ajax
			});
	- Common JS (Nativo do NodeJS)
		//'express': vai procurar na pasta node_modules se não passar nenhuma barra
		var express = require('express')
	- ES6 (mais comum de usar no React)
		import React from 'react';


	- code.pen
		importar as bibliotecas:
		 https://cdnjs.cloudflare.com/ajax/libs/react/15.6.1/react.min.js
		 https://cdnjs.cloudflare.com/ajax/libs/react/15.6.1/react-dom.min.js

	Aula2.10 - Ferramentas úteis
		- Site: Can I use: é possível ver o q navegador suporta.
		- Babel: O Babel transforma o seu código de ES6 para ES5 (versão que a maioria dos browsers dá suporte hoje). (Site: babeljs.io)
			const e Destructiing -> ele transforma em var e array normal;
			x => x**2 (x elevado a 2) -> operador novo 
			com o babel ele transforma para maneira normal:
				[1,2,3,4].map(function(x){
					return Math.pow(x,2);
				})
		- webpack - gerencia assets. cria bundle de código fonts (similar aos .min)

	Aula4.12
		Introdução ao React-A javascript library for building user interfaces. (reactjs.org)

		
	Aula5.24
		Dependências: npm (gerenciador de pacote do node)
			- NodeJS - Executa o JS (necessário)
			- Java para AndroidStudio e emulador
			- AndroidStudio - IDE c emulador Android
			- XCode - IDE c emulador Iphone
			- Watchman - Nos ajuda com o hot reaload
			- Expo - Leva seu código do PC p o celular (app para o celular)

		- Escolher se vai usar o celular para visualizar o código ou um emulador. 
			- No celular usar o Expo
		- Mac - NodeJS, Watchman
			- Iphone - XCode
			- Android - Java e AndroidStudio


			Instalando no MAC:
			- Instalar o brew
				- Usar o brew p instalar o Node e o Watchman.
				Rodar o comando como NAO ROOT.
				- Vai pedir password algumas vezes. Informar o passw do PC
				$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
			- Instalar o Node e o Watchman
				$ brew install node
				$ brew install watchman
			- Instalar o React Native CLI
				- Rodar o comando como ROOT.
				$ sudo su -
				$ npm install -g react-native-cli

				$ yarn add é similar ao $npm install
			- Criar novo projeto
				$ create-react-native-app (se n reconhecer roda: $ npm i -g create-react-native-app)
				$ npm run android (rodando e preparando o emulador)
			- Instalar a linguagem Babel no Sublime
				http://www.storybench.org/install-babel-packages-sublime-text-3/

	- React linguagem 
		<View> faz papel da <div>
		<Text> faz papel do <span> ou <p>

	- Erro: "Building JavaScript bundle Failed building JavaScript bundle." 
		Correção:
		$ npm i metro-bundler

	- Coisas clicáveis - Button - botoes
		TouchableHighlight - No clique ele fica brilhante
		TouchableNativeFeedback - Só funciona no Android
		TouchableOpacity - No clique ele fica opaco
		TouchableWithoutFeedback - No clique nao acontece nada visual

	- Firebase (https://console.firebase.google.com/project/series-e058b/authentication/users)
		- Criei um usuário.

	- Icones:
		https://fontawesome.com
		https://www.flaticon.com
                https://sergiotapia.me/how-to-use-fontawesome-in-your-react-native-applications-ios-and-android-80933b2ae10d

	$ npm install --save react-navigation
	$ npm install --save firebase
	$ npm install --save redux react-redux
	$ npm install --save redux-thunk
