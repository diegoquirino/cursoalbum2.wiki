# Funcionalidade

* **FUNC003** : Editar Configurações do Usuário

# Perfis com acesso à funcionalidade

* Administrador
* O próprio Usuário

# Cenários

Nesta seção serão detalhados os comportamentos, em forma de cenários elencados para a funcionalidade.

## Cenário 1: Edição do Usuário com Sucesso

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>preencho o nome com dados válidos (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>desejo alterar a senha (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>preencho os dados de documentação e contato com dados válidos (<a href="../wiki/RN004">RN004</a>, <a href="../wiki/RN005">RN005</a>, <a href="../wiki/RN006">RN006</a>)
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG013</a> é exibida
</pre>

[<< Página Inicial](../wiki)