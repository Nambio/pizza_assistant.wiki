<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-exemplo-de-chatbot-com-watson-assistant-em-nodejs" class="anchor" aria-hidden="true" href="#exemplo-de-chatbot-com-watson-assistant-em-nodejs"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Exemplo de Chatbot com Watson Assistant em Node.js</h1>
<p>Este aplicação é uma demo de Front End de chatbot em Node.js que utiliza a API de Watson Assistant. Basta criar uma instância do Watson Assistant na <a href="https://console.bluemix.net" rel="nofollow">IBM Cloud</a>, colocar as credenciais neste app e fazer o deploy.</p>

<h2><a id="user-content-executar-o-app-localmente" class="anchor" aria-hidden="true" href="#executar-o-app-localmente"></a>Executar o app localmente</h2>
<ol>
<li>
<p>Instalar <a href="https:/nodejs.org/">Node.js</a> no seu computador.</p>
</li>
<li>
<p>Acessar a pasta do projeto</p>
</li>
</ol>
<div class="highlight highlight-source-shell"><pre><span class="pl-c1">cd</span> pizza_assistant</pre></div>
<ol start="3">
<li>Execute o comando abaixo para instalar as dependências do app</li>
</ol>
<div class="highlight highlight-source-js"><pre>npm install</pre></div>
<ol start="4">
<li>
<p>Altere o arquivo <strong>app.js</strong> e coloque as credenciais do Watson Assistant, <strong>username</strong> e <strong>password</strong>, e o workspace_id</p>
</li>
<li>
<p>Execute o comando abaixo para subir o servidor Node.js</p>
</li>
</ol>
<div class="highlight highlight-source-js"><pre>node app.js</pre></div>
<ol start="6">
<li>Acesse a aplicação no seu navegador no link <a href="http://localhost" rel="nofollow">http://localhost</a></li>
</ol>
</article>