**program:**

![program](https://github.com/harsssh/minishell/assets/66548698/04c9821d-02cb-40b4-b556-acd6bc26cc63)

```
program  ::= linebreak ( complete_command ( newline_list complete_command )* linebreak )?
```

**complete_command:**

![complete_command](https://github.com/harsssh/minishell/assets/66548698/300d01fe-4640-403f-a2fa-89a0e8b1c08e)

```
complete_command
         ::= and_or ( separator_op and_or )* separator_op?
```

referenced by:

* program

**and_or:**

![and_or](https://github.com/harsssh/minishell/assets/66548698/98e3e797-b9b9-40b9-9143-9a38dcdf1a9c)

```
and_or   ::= pipeline ( ( 'AND_IF' | 'OR_IF' ) linebreak pipeline )*
```

referenced by:

* complete_command
* compound_list

**pipeline:**

![pipeline](https://github.com/harsssh/minishell/assets/66548698/2ab2c7f9-036b-40fc-b495-2f07fb179ed5)

```
pipeline ::= 'Bang'? command ( '|' linebreak command )*
```

referenced by:

* and_or

**command:**

![command](https://github.com/harsssh/minishell/assets/66548698/e9a05a73-95ab-448d-8155-dc11f614f385)

```
command  ::= simple_command
           | compound_command redirect_list?
           | function_definition
```

referenced by:

* pipeline

**compound_command:**

![compound_command](https://github.com/harsssh/minishell/assets/66548698/8e43e0f8-4abd-44e4-a14c-dcc5c967c12a)

```
compound_command
         ::= brace_group
           | subshell
           | for_clause
           | case_clause
           | if_clause
           | while_clause
           | until_clause
```

referenced by:

* command
* function_body

**subshell:**

![subshell](https://github.com/harsssh/minishell/assets/66548698/03bfc24c-9c9f-465c-8821-e110ee53ecb7)

```
subshell ::= '(' compound_list ')'
```

referenced by:

* compound_command

**compound_list:**

![compound_list](https://github.com/harsssh/minishell/assets/66548698/37beeef7-a77b-4ad2-a1da-d56db697a120)

```
compound_list
         ::= linebreak and_or ( separator and_or )* separator?
```

referenced by:

* brace_group
* case_item
* case_item_ns
* do_group
* if_clause
* subshell
* until_clause
* while_clause

**for_clause:**

![for_clause](https://github.com/harsssh/minishell/assets/66548698/fb085343-0140-4971-8737-f3b0736c5c1a)

```
for_clause
         ::= 'For' 'NAME' ( ( linebreak 'in' 'WORD'* )? sequential_sep )? do_group
```

referenced by:

* compound_command

**case_clause:**

![case_clause](https://github.com/harsssh/minishell/assets/66548698/20ee30db-7a65-41db-abb6-9c4cc0495ff5)

```
case_clause
         ::= 'Case' 'WORD' linebreak 'in' linebreak ( case_list | case_list_ns )? 'Esac'
```

referenced by:

* compound_command

**case_list_ns:**

![case_item_ns](https://github.com/harsssh/minishell/assets/66548698/5ee52c76-3236-45b6-88ff-1449488bb891)

```
case_list_ns
         ::= case_list? case_item_ns
```

referenced by:

* case_clause

**case_list:**

![case_list](https://github.com/harsssh/minishell/assets/66548698/7d594089-7496-43e3-a0fe-9d830d00afe0)

```
case_list
         ::= case_item+
```

referenced by:

* case_clause
* case_list_ns

**case_item_ns:**

![case_item_ns](https://github.com/harsssh/minishell/assets/66548698/079272c8-8cc4-4736-9400-c281cb4f3dca)

```
case_item_ns
         ::= '('? pattern ')' ( linebreak | compound_list )
```

referenced by:

* case_list_ns

**case_item:**

![case_item](https://github.com/harsssh/minishell/assets/66548698/ee3d160d-4858-46c4-bb5d-eca831bf4fa9)

```
case_item
         ::= '('? pattern ')' ( linebreak | compound_list ) 'DSEMI' linebreak
```

referenced by:

* case_list

**pattern:**

![pattern](https://github.com/harsssh/minishell/assets/66548698/9cb8217b-3bad-49b2-83df-6ce0d9d3509f)

```
pattern  ::= 'WORD' ( '|' 'WORD' )*
```

referenced by:

* case_item
* case_item_ns

**if_clause:**

![if_clause](https://github.com/harsssh/minishell/assets/66548698/0ea3f501-8c84-4fa4-9589-ec57040b9b02)

```
if_clause
         ::= 'If' compound_list 'Then' compound_list ( ( 'Elif' compound_list 'Then' compound_list )* ( 'Elif' compound_list 'Then' | 'Else' ) compound_list )? 'Fi'
```

referenced by:

* compound_command

**while_clause:**

![while_clause](https://github.com/harsssh/minishell/assets/66548698/a7e7c85c-497e-499a-b919-f919b188263e)

```
while_clause
         ::= 'While' compound_list do_group
```

referenced by:

* compound_command

**until_clause:**

![until_clause](https://github.com/harsssh/minishell/assets/66548698/a000e92b-daa5-426a-8ce1-43822b4d40ca)

```
until_clause
         ::= 'Until' compound_list do_group
```

referenced by:

* compound_command

**function_definition:**

![function_definition](https://github.com/harsssh/minishell/assets/66548698/52cb89ea-6a40-4950-87b7-c4ae986ce771)

```
function_definition
         ::= 'NAME' '(' ')' linebreak function_body
```

referenced by:

* command

**function_body:**

![function_body](https://github.com/harsssh/minishell/assets/66548698/2ab3f7a8-a6b4-4ec1-9ceb-9a7f00fd541c)

```
function_body
         ::= compound_command redirect_list?
```

referenced by:

* function_definition

**brace_group:**

![brace_group](https://github.com/harsssh/minishell/assets/66548698/27e64d9b-a179-41cf-ad82-e60ee2feddc6)

```
brace_group
         ::= 'Lbrace' compound_list 'Rbrace'
```

referenced by:

* compound_command

**do_group:**

![do_group](https://github.com/harsssh/minishell/assets/66548698/03fa2af5-28c2-4f59-9374-1fedc3cd9505)

```
do_group ::= 'Do' compound_list 'Done'
```

referenced by:

* for_clause
* until_clause
* while_clause

**simple_command:**

![simple_command](https://github.com/harsssh/minishell/assets/66548698/906df7ae-42b1-45e8-91cf-f47ec361337d)

```
simple_command
         ::= ( io_redirect | 'ASSIGNMENT_WORD' )+ ( 'WORD' cmd_suffix? )?
           | 'WORD' cmd_suffix?
```

referenced by:

* command

**cmd_suffix:**

![cmd_suffix](https://github.com/harsssh/minishell/assets/66548698/e68b7b45-f4ac-4952-b3b0-bbe63bab49cb)

```
cmd_suffix
         ::= ( io_redirect | 'WORD' )+
```

referenced by:

* simple_command

**redirect_list:**

![redirect_list](https://github.com/harsssh/minishell/assets/66548698/8738a037-a6ec-4b4c-bc47-dce167943c82)

```
redirect_list
         ::= io_redirect+
```

referenced by:

* command
* function_body

**io_redirect:**

![io_redirect](https://github.com/harsssh/minishell/assets/66548698/34edba05-7aaf-476d-8bf1-7420ec746b10)

```
io_redirect
         ::= 'IO_NUMBER'? ( io_file | io_here )
```

referenced by:

* cmd_suffix
* redirect_list
* simple_command

**io_file:**

![io_file](https://github.com/harsssh/minishell/assets/66548698/427acfb4-c24c-46bf-84f3-113e3f7d376b)

```
io_file  ::= ( '<' | 'LESSAND' | '>' | 'GREATAND' | 'DGREAT' | 'LESSGREAT' | 'CLOBBER' )
                  'WORD'
```

referenced by:

* io_redirect

**io_here:**

![io_here](https://github.com/harsssh/minishell/assets/66548698/78fee694-ba92-4014-8a48-63b356913b75)

```
io_here  ::= ( 'DLESS' | 'DLESSDASH' ) 'WORD'
```

referenced by:

* io_redirect

**newline_list:**

![newline_list](https://github.com/harsssh/minishell/assets/66548698/96f362ad-dc80-4691-b961-512229584ae4)

```
newline_list
         ::= 'NEWLINE'+
```

referenced by:

* linebreak
* program
* separator
* sequential_sep

**linebreak:**

![linebreak](https://github.com/harsssh/minishell/assets/66548698/00bcbe7f-4077-40c1-8ec9-c961cfa6907d)

```
linebreak
         ::= newline_list
           | ''
```

referenced by:

* and_or
* case_clause
* case_item
* case_item_ns
* compound_list
* for_clause
* function_definition
* pipeline
* program
* separator
* sequential_sep

**separator_op:**

![separator_op](https://github.com/harsssh/minishell/assets/66548698/1f37270a-297f-4a3c-8619-130598c3b71c)

```
separator_op
         ::= '&'
           | ';'
```

referenced by:

* complete_command
* separator

**separator:**

![separator](https://github.com/harsssh/minishell/assets/66548698/36275b0a-3943-4ea7-b399-16a0b4ba9e97)

```
separator
         ::= separator_op linebreak
           | newline_list
```

referenced by:

* compound_list

**sequential_sep:**

![sequential_sep](https://github.com/harsssh/minishell/assets/66548698/92c68412-a9c5-4513-b17d-07d86d773d9a)

```
sequential_sep
         ::= ';' linebreak
           | newline_list
```

referenced by:

* for_clause