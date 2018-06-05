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
<b>E        </b>desejo alterar a senha, utilizando dados válidos (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>preencho os dados de documentação e contato com dados válidos (<a href="../wiki/RN004">RN004</a>, <a href="../wiki/RN005">RN005</a>, <a href="../wiki/RN006">RN006</a>)
<b>E        </b>pressiono a opção para editar as configurações do usuário
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG013</a> é exibida
</pre>

## Cenário 2: O usuário não informou dados nos campos obrigatórios do formulário

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>deixo vazio todos os campos Obrigatórios do formulário (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono a opção para editar as configurações do usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 3: O usuário não repetiu corretamente a senha

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>informo a senha atual válida e uma nova senha válida (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>informo, na confirmação de nova senha, uma senha válida diferente da anterior (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono a opção para editar as configurações do usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG005</a> é exibida
</pre>

## Cenário 4: O usuário deixou a nova senha em branco

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>informo a senha atual válida (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>deixo em branco (ou com espaços em branco) a nova senha e a confirmação de nova senha 
<b>E        </b>pressiono a opção para editar as configurações do usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 5: O usuário informou a senha atual incorretamente

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>informo a senha atual válida, porém não é a senha do usuário atual (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>preencho a nova senha e a confirmação de nova senha com senhas válidas e iguais (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>pressiono a opção para editar as configurações do usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG014</a> é exibida
</pre>

## Cenário 6: O usuário informou dados inválidos nos campos do formulário

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>onde possível, informo dados inválidos nos campos do formulário (<a href="../wiki/RN003">RN003</a>, <a href="../wiki/RN004">RN004</a>, <a href="../wiki/RN005">RN005</a>, <a href="../wiki/RN006">RN006</a>) - ou seja, em desacordo com a respectiva máscara
<b>E        </b>pressiono a opção para editar as configurações do usuário
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG015</a> é exibida
</pre>

## Cenário 7: O usuário decide excluir a sua conta

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>pressiono a opção para excluir a conta
<b>E        </b>uma janela de confirmação de operação é exibida (<a href="../wiki/TL003">Item 8, TL003</a>)
<b>E        </b>pressiono a opção para confimar
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC001">FUNC001</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG017</a> é exibida
</pre>

## Cenário 8: O usuário desiste de excluir a sua conta

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>pressiono a opção para excluir a conta
<b>E        </b>uma janela de confirmação de operação é exibida (<a href="../wiki/TL003">Item 8, TL003</a>)
<b>E        </b>pressiono a opção para cancelar (ou fecho a janela modal)
<b>Então    </b>volto para a tela principal da <a href="../wiki/FUNC003">FUNC003</a>
<b>E        </b>o usuário não foi excluído.
</pre>

## Cenário 9: O usuário desiste de modificar as configurações do seu usuário

<pre>
<b>Dado     </b>que desejo modificar as configurações do meu usuário
<b>Quando   </b>altero o nome com dados válidos (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>desejo alterar a senha, utilizando dados válidos (<a href="../wiki/RN002">RN002</a>)
<b>E        </b>altero os dados de documentação e contato com dados válidos (<a href="../wiki/RN004">RN004</a>, <a href="../wiki/RN005">RN005</a>, <a href="../wiki/RN006">RN006</a>)
<b>E        </b>pressiono a opção para cancelar
<b>Então    </b>sou redirecionado para a <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>nenhum dado do usuário foi alterado
</pre>

[<< Página Inicial](../wiki)