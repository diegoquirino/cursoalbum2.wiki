# Funcionalidade

* **FUNC001** : Autenticação do Usuário

# Perfis com acesso à funcionalidade

* Público

# Cenários

Nesta seção serão detalhados os comportamentos, em forma de cenários elencados para a funcionalidade.

## Cenário 001: Autenticação do usuário com sucesso

<pre>
<b>Dado     </b>que desejo realizar a autenticação no sistema
<b>Quando   </b>informo um e-mail e uma senha válidos (<a href="../wiki/RN001">RN001</a>, <a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono o botão para entrar na aplicação
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG001</a> é exibida
</pre>

## Cenário 002: O usuário não está registrado no sistema

<pre>
<b>Dado     </b>que desejo realizar a autenticação no sistema
<b>Quando   </b>informo um e-mail válido, porém não registrado no sistema (<a href="../wiki/RN001">RN001</a>)
<b>E        </b>informo uma senha válida (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono o botão para entrar na aplicação
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG002</a> é exibida
</pre>

## Cenário 003: O usuário informou uma senha que não corresponde a do usuário

<pre>
<b>Dado     </b>que desejo realizar a autenticação no sistema
<b>Quando   </b>informo um e-mail válido (<a href="../wiki/RN001">RN001</a>)
<b>E        </b>informo uma senha válida, porém não corresponde à senha do usuário (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono o botão para entrar na aplicação
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG002</a> é exibida
</pre>

## Cenário 004: O usuário não informou dados nos campos do formulário

<pre>
<b>Dado     </b>que desejo realizar a autenticação no sistema
<b>Quando   </b>não informo e-mail e/ou senha (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono o botão para entrar na aplicação
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 005: O usuário informou e-mail e/ou senha inválido

<pre>
<b>Dado     </b>que desejo realizar a autenticação no sistema
<b>Quando   </b>informo o email inválido e/ou a senha inválida (<a href="../wiki/RN001">RN001</a>, <a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono o botão para entrar na aplicação
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG002</a> é exibida
</pre>

[<< Página Inicial](../wiki)