# Funcionalidade

* **FUNC002** : Registro de Usuário

# Perfis com acesso à funcionalidade

* Público

# Cenários

Nesta seção serão detalhados os comportamentos, em forma de cenários elencados para a funcionalidade.

## Cenário 1: Registro de novo usuário com sucesso

<pre>
<b>Dado     </b>que quero registrar um novo usuário
<b>Quando   </b>informo um nome, um e-mail e uma senha/repetir senha válidos (<a href="../wiki/RN003">RN003</a>, <a href="../wiki/RN001">RN001</a> e <a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono a opção para criar um novo usuário
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC001">FUNC001</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG004</a> é exibida
</pre>

## Cenário 2: O usuário não repetiu corretamente a senha

<pre>
<b>Dado     </b>que quero registrar um novo usuário
<b>Quando   </b>informo um nome, um e-mail e uma senha válidos (<a href="../wiki/RN003">RN003</a>, <a href="../wiki/RN001">RN001</a> e <a href="../wiki/RN002">RN002</a>)
<b>E        </b>informo, em repetir a senha, uma senha válida diferente da anterior (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono a opção para criar um novo usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG005</a> é exibida
</pre>

## Cenário 3: O usuário não informou dados nos campos do formulário

<pre>
<b>Dado     </b>que quero registrar um novo usuário
<b>Quando   </b>não informo nome, e-mail e/ou senha (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono a opção para criar um novo usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 4: O usuário informou e-mail e/ou senha inválido

<pre>
<b>Dado     </b>que quero registrar um novo usuário
<b>Quando   </b>informo o e-mail inválido e/ou a senha inválidos (<a href="../wiki/RN001">RN001</a> e <a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono a opção para criar um novo usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG002</a> é exibida
</pre>

## Cenário 1: O usuário desiste de registrar um novo usuário

<pre>
<b>Dado     </b>que quero registrar um novo usuário
<b>Quando   </b>informo um nome, um e-mail e uma senha/repetir senha válidos (<a href="../wiki/RN003">RN003</a>, <a href="../wiki/RN001">RN001</a> e <a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono a opção cancelar
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC001">FUNC001</a>, sem mensagem na tela
</pre>

[<< Página Inicial](../wiki)