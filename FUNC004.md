# Funcionalidade

* **FUNC004** : Manter Álbuns

# Perfis com acesso à funcionalidade

* Administrador
* O Próprio Usuário

# Cenários

Nesta seção serão detalhados os comportamentos, em forma de cenários elencados para a funcionalidade.

## Cenário 1: Criar um novo álbum

<pre>
<b>Dado     </b>que desejo criar um novo álbum
<b>Quando   </b>informo um nome válido (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>pressiono a opção adicionar
<b>Então    </b>me mantenho na <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG016</a> é exibida
</pre>

## Cenário 2: O usuário não informou dados nos campos obrigatórios do formulário para criar um novo álbum

<pre>
<b>Dado     </b>que desejo criar um novo álbum
<b>Quando   </b>deixo vazio os campos obrigatórios do formulário (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono a opção adicionar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 3: O usuário informou dados inválidos nos campos do formulário para criar um novo álbum

<pre>
<b>Dado     </b>que desejo criar um novo álbum
<b>Quando   </b>onde possível, informo dados inválidos nos campos do formulário (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>pressiono a opção adicionar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG015</a> é exibida
</pre>

## Cenário 4: Modificar um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o álbum selecionado é exibida (<a href="../wiki/TL004">Item 4, TL004</a>)
<b>E        </b>preencho o nome com dados válidos (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>escolho o tipo de evento da lista (<a href="../wiki/RN007">RN007</a>)
<b>E        </b>pressiono a opção editar
<b>Então    </b>me mantenho na janela atual
<b>E        </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 5: O usuário não informou dados nos campos obrigatórios do formulário ao modificar um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o álbum selecionado é exibida (<a href="../wiki/TL004">Item 4, TL004</a>)
<b>E        </b>deixo vazio os campos obrigatórios do formulário (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono a opção editar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 6: O usuário informou dados inválidos nos campos do formulário ao modificar um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o álbum selecionado é exibida (<a href="../wiki/TL004">Item 4, TL004</a>)
<b>E        </b>onde possível, informo dados inválidos nos campos do formulário (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>pressiono a opção editar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG015</a> é exibida
</pre>

## Cenário 7: Visualizar as fotos de um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono o link correspondente ao nome de um dos cartões (<a href="../wiki/TL004">Item 3.1, TL004</a>)
<b>Então    </b>sou redirecionado para <a href="../wiki/FUNC005">FUNC005</a>
</pre>

## Cenário 8: Excluir um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono a opção excluir em um dos cartões
<b>E        </b>uma janela de confirmação de operação é exibida (<a href="../wiki/TL004">Item 5, TL004</a>)
<b>E        </b>pressiono Sim
<b>Então    </b>volto para a tela principal da <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG019</a> é exibida
</pre>

## Cenário 9: O usuário desiste de excluir um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono a opção excluir em um dos cartões
<b>E        </b>uma janela de confirmação de operação é exibida (<a href="../wiki/TL004">Item 5, TL004</a>)
<b>E        </b>pressiono Não
<b>Então    </b>volto para a tela principal da <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>o álbum selecionado não foi excluído
</pre>

[<< Página Inicial](../wiki)