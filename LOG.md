# Introducción

Para trabajar con las FPGAs libres, o en general con cualquier otro entorno de software, es necesario instalar herramientas de desarrollo. Y esto es algo que no suele ser fácil, porque son herramientas que avanzan muy rápido, y siempre se necesitan sus últimas versiones. Normalmente hay que compilarlas directamente a partir del repositorio

PERO esto es un problema para la gente que no tiene tantos conocimientos técnicos

El entorno [nix](https://nixos.org/learn/) lo veo muy prometedor. Todavía es para desarrolladores, pero puede permitirnos crear backends donde se instalen fácilmente todas las herramientas necesarias

Mi idea es aprender y profundizar en Nix, con evaluarlo para ver cómo puede servir para estos propósitos

Aunque no llegase a servir para el usaurio final, sí que puede ser muy interesante para los estudiantes. Por ejemplo, para trabajar con el riscv, permitiría instalar fácilmente las herramientas de compilación. Cosa que actualmente es complejo, y requiere tiempo y conocimientos

# Miércoles, 20-Mayo-2026

Comienzo leyendo la documentación oficial: https://nix.dev/tutorials/first-steps/ad-hoc-shell-environments

## cowsay

Empezamos con el ejemplo hola mundo de la documentación. Ya tengo instalado Nix. Lo he instalado con este comando:

```bash
curl -L https://nixos.org/nix/install | sh
```

En el terminal actual NO tengo instalado el programa `cowsay`:

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_01-cowsay.png)  

Vamos a abrir un **terminal** en el que esté instalada la herramienta `cowsay`. PERO solo en ese terminal, NO EN EL SISTEMA. Ejecutamos este comando: `nix-shell -p cowsay`

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_02-cowsay.png)  

Nos fijamos en el prompt, que HA CAMBIADO: `[nix-shell:~]$`. Nos indica que estamos en la **shell de nix**. Ahora si ejecutamos el programa `cowsay` sí lo podemos ver!

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_03-cowsay.png)  

De la shell de nix salimos con `exit` o pulsando **Ctrl-D**

También se puede ejecutar directamente un comando, sin entrar en la shell: ```nix-shell -p cowsay --run "cowsay Nix"```

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_04-cowsay.png)  

PERO EL COMANDO `cowsay` NO ESTÁ INSTALADO EN EL SISTEMA!!

## Búsqueda de paquetes

Los paquetes de nix se encuentra en esta URL: https://search.nixos.org/packages  
Ahí se pueden buscar los que se quieran

## Probando multiples paquetes

Vamos a abrir una shell de nix que tenga git, npm y python3.15. Ejecutamos: `nix-shell -p git npm python315`

Se bajan los paquetes y se instalan. Tarda un poco, y se baja mcuhas cosas la primera vez. Una vez que ya están instalados, si volvemos a ejecutarlo entramos en la shell directamente, muy rápidamente!

Comprobamos los ejecutables:

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_05-many-cmds.png)  

Se instalan en `/nix/store`. Cada uno comienza por un número identificativo muy largo y feo, seguido del nombre del paquete

El comando which también sirve para comprobar la versión de las herramientas instalada
¡Tenemos node 24.14 instalado! En un plis!!!. Es más... podemos tener instalados TODOS los nodes que queramos!!!

## Limpiando la tienda

Los paquetes que se han instalado al vuelo, es posible que ya no se necesiten más. Lo limpiamos con este comando: `nix-collect-garbage`

Al ejecutarlo se muestra algo como esto:

```bash
obijuan@JANEL:~$ nix-collect-garbage
finding garbage collector roots...
removing stale temporary roots file "/nix/var/nix/temproots/190158"
removing stale temporary roots file "/nix/var/nix/temproots/176928"
removing stale temporary roots file "/nix/var/nix/temproots/190733"
removing stale temporary roots file "/nix/var/nix/temproots/189389"
removing stale temporary roots file "/nix/var/nix/temproots/181582"
removing stale temporary roots file "/nix/var/nix/temproots/190981"
removing stale temporary roots file "/nix/var/nix/temproots/190067"
[...]
deleting '/nix/store/h9lc1dpi14z7is86ffhl3ld569138595-audit-tmpdir.sh'
deleting '/nix/store/j2zlvksmwzs79zvsqmz45jn39zsyr31f-bash52-002.drv'
deleting '/nix/store/mvm43wj7141pxvhnpxpljgic4c24gf6i-musl.patch.drv'
deleting unused links...
note: hard linking is currently saving -4.0 KiB
2684 store paths deleted, 5.0 GiB freed
obijuan@JANEL:~$
```
## Shell persistente

Podemos configurar una shell para que siempre tenga los mismos paquetes. Este es el fichero que se comparte con la comunidad, para tener exactamente el mismo entorno!

Creamos el fichero `shell.nix`, que es el que automáticamente abre nix por defecto

* **Fichero**: `shell.nix`

```nix
let
  nixpkgs = fetchTarball "https://github.com/NixOS/nixpkgs/tarball/nixos-24.05";
  pkgs = import nixpkgs { config = {}; overlays = []; };
in

pkgs.mkShellNoCC {
  packages = with pkgs; [
    cowsay
    lolcat
  ];
}
```

Con sólo invocar `nix-shell` se nos abre la shell con cowsay y lolcat:

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_06-shell.png)  


## Variables de entorno

Modificamos el fichero `shell.nix` para incluir la variable de entorno `SALUDO`

```nix
let
  nixpkgs = fetchTarball "https://github.com/NixOS/nixpkgs/tarball/nixos-24.05";
  pkgs = import nixpkgs { config = {}; overlays = []; };
in

pkgs.mkShellNoCC {
  packages = with pkgs; [
    cowsay
    lolcat
  ];

    #-- Variable de entorno
    SALUDO = "Hola nix!!!!";
}
```

Lo comprobamos:

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_07-shell-vars.png)  

## Comandos de arranque

Los comandos de arranque se ponen en el atributo `shellHook`

```nix
let
  nixpkgs = fetchTarball "https://github.com/NixOS/nixpkgs/tarball/nixos-24.05";
  pkgs = import nixpkgs { config = {}; overlays = []; };
in

pkgs.mkShellNoCC {
  packages = with pkgs; [
    cowsay
    lolcat
  ];

    #-- Variable de entorno
    SALUDO = "Hola nix!!!!";

  #-- Comando a ejecutar al arrancar la shell
  shellHook = ''
    echo $SALUDO | cowsay | lolcat
  '';
}
```

Al arrancar el entorno, automáticamente se ejecuta el comando, y vemos la vaca

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-20_08-shell-start-up.png)  

# Jueves, 21-Mayo-2026

## Lenguaje nix

El lenguaje nix es complicado, porque es funcional. A mí personalmente me cuesta mucho entenderlo... pero vamos poco a poco. Lo primero es disponer de un termina nix para ejecutar programas en lenguaje nix. Se llama `nix repl`

```bash
obijuan@JANEL:~/test$ nix repl
Nix 2.34.7
Type :? for help.
nix-repl>
```

Se evalúan **expresiones** y se devuelve un **valor**

```bash
nix-repl> 1+2
3

nix-repl>
```
Los valores pueden ser números o cadenas

```bash
nix-repl> 2
2

nix-repl> "hola"
"hola"

nix-repl>
```

En estos dos ejemplo se introducen dos expresiones compuestas únicamente por dos valores. Uno es un número y el otro es una cadena. La evaluación es trivial: se devuelve el propio valor

Vamos ahora a agrupar valores. Tenemos las agrupaciones típicas: Listas o conjuntos de atributos. Ejemplo de listas:

```bash 
nix-repl> [1 2 3 "hola"]
[
  1
  2
  3
  "hola"
]

nix-repl>
```

Por supuesto existe la lista vacía, y podemos anidar listas en listas

```bash
nix-repl> []
[ ]

nix-repl> [ [] [] 1 2 [1 2] ]
[
  [ ... ]
  [ ... ]
  1
  2
  [ ... ]
]
```

La lista de atributos son **diccionarios**. Son un conjunto de **nombres** y **valores**. A cada nombre se le asigna un valor

```bash
nix-repl> {}
{ }

nix-repl> { a=1; b=2; }
{
  a = 1;
  b = 2;
}

nix-repl>
```

## La instruccion let...in

La instrucción `let` permite crear una variable con un nombre al que se le asigna un valor. PERO las variables NO son globales. Sólo existen dentro de un ámbito, definido por una expresión

Partimos de la expresión `n + 1`. Si la introducimos se produce un error, porque el sistema no conoce la variable `n`

```bash
nix-repl> n + 1
error: undefined variable 'n'
       at «string»:1:1:
            1| n + 1
             | ^

nix-repl>
```

La instruccion `let` nos permite asignar un valor a `n` para usar en el ámbito dentro de `in`. Y sólo en ese ámbito

```bash
nix-repl> let n=1; in n+1
2

nix-repl>
```

Lo que se evalúa es `n+1`, cuando `n=1`, lo que devuelve el valor 2
Las estructuras let...in se suelen escribir en vertical, para diferencias las dos partes: la asignación de variables y la expresión que se evalúa usando esas variables

Dentro del bloque `let...in` se pueden meter todas las asignaciones que se quiera:

```nix
let
  n=1;
  m=2;
in
  n + m
```

Si lo metemos en el intérprete devolverá el valor 3

Las asignaciones también pueden ser a diccionarios. Esto permite dar nombres a los diccionarios:

```nix
let 
  ficha = {
    name = "hola";
    id = 1;
  };
in
  ficha
```

La expresión que estamos evaluando aquí es `ficha`. Si lo metemos en el intérprete devolverá el valor:

```nix
{
  id = 1;
  name = "hola";
}
```

Una vez definido este diccionario ficha podemos acceder a sus atributos `name` e `id` utilizando ficha.name y ficha.id respectivamente

```nix
let 
  ficha = {
    name = "hola";
    id = 1;
  };
in 
  ficha.name
```
La expresión a evaluar es `ficha.name`, que devuelve `"hola"`

En este ejemplo devolvemos una lista con todos los atributos del diccionario

```nix
let 
  ficha = {
    a = 1;
    b = 2;
    c = 3;
  };
in
 [ ficha.a ficha.b ficha.c ]
```
Se evalúa `[ficha.a ficha.b ficha.c]` que devuelve el valor `[1 2 3]`

Para no tener que estar poniendo todo el rato el prefijo `ficha`, podemos utilizar `with ficha;`. Es equivalente:

```nix
let
  ficha = {
    a = 1;
    b = 2;
    c = 3;
  };
in
  with ficha; [a b c]
```

El resultado es el mismo: `[1 2 3]`

La instrucción `inherit x`, define la expresión `x=x`. Crea una nueva variable x inicializada al valor x de la variable exterior

```nix
let
  x = 1;
  y = 2;
in
{
  inherit x y;
}
```

Al evaluar `{inherit x y}` se crea un nuevo diccionario con los atributos x, y, que valen lo mismo que las variables x,y: `{x=1, y=2}`

## Interpolación de cadenas

Podemos crear nuevas cadenas a partir de otras

```nix
let 
  name="obijuan";
in
  "Hola ${name}"
```

Esto devuelve el valor `"Hola obijuan"`

El operador `+` dentro de `${}` nos permite concatenas cadenas:

```nix
let 
  a="*";
in
  "${a+a}"
```
Genera la cadena `"**"`

## Cadenas indentadas

Podemos definir cadenas multilínea utilizando las dobles comillas ''

```nix
''
  cmd1
  cmd2
''
```

Devuelve la cadena: `"cmd1\ncmd2\n"`. Lo interesante es que SE HA QUITADO EL INDENTADO

## Rutas (paths)

Los nombres de las rutas no se tratan como cadenas directamente. Podemos definir una ruta absoluta empezando con `/`

```nix
nix-repl> /hola/dir1/dir2
/hola/dir1/dir2

nix-repl>
```

Hemos usado la ruta `/hola/dir1/dir2`. NO TIENE PORQUÉ EXISTIR!!!

Si usamos la notación `./` obtenemos la ruta completa referida a nuestro directorio actual

```bash
obijuan@JANEL:~/test$ nix repl 
Nix 2.34.7
Type :? for help.
nix-repl> ./hola
/home/obijuan/test/hola

nix-repl>
```

Es decir, que la ruta `./hola` se evalúa a `/home/obijuan/test/hola` (El directorio /home/obijuan/test es en el que estoy trabajando)

Para obtener el directorio actual usamos `./.`

```bash
nix-repl> ./.
/home/obijuan/test

nix-repl>
```

Con `..` obtenemos la ruta al directorio anterior:

```nix
nix-repl> ../hola
/home/obijuan/hola

nix-repl> ../.
/home/obijuan

nix-repl>
```

## Rutas de búsqueda

Los paquetes Nix se buscan en la ruta especificada por `<nixpkgs>`, donde `nixpkgs` es una palabra reservada

```nix
nix-repl> <nixpkgs>
/nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs

nix-repl>
```

Ese es el **path real** en nuestro sistema donde están definidos todos los paquetes de nix. Este repositorio se lo ha bajado de https://github.com/nixos/nixpkgs

Este directorio existe en nuestro sistema:

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-21_01-nixpkgs.png)  

Podemos acceder a subidirectorios dentro del fácilmente:

```nix
nix-repl> <nixpkgs/lib>
/nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs/lib

nix-repl>
```

## Funciones

Las funciones níx **solo tienen 1 argumento**, pero podemos utilizar argumentos simples, listas, diccionarios... o incluso otra función

Definimos la función más sencilla: una de incremento

```nix
nix-repl> x: x + 1
«lambda @ «string»:1:1»

nix-repl>
```

Devuelve **una función**. Son anónimas (lambda)

A la función le asignamos un nombre mediante `let`, que sólo se puede usar en una expresión

```nix
let
  inc = x: x + 1;
in
  inc
```
Hemos llamada `inc`  a la función, que se devuelve. El resultado es el mismo que el ejemplo anterior

Para aplicar la función a su argumento simplemente colocamos el valor a la derecha

```nix
let
  inc = x: x + 1;
in
  inc 2
```
Lo que devuelve el valor `3`. La llamada a la función es `inc 2`

Para evitar ambiguedades muchas veces se evalúa la función poniéndola entre paréntesis: `(inc 2)`. El resultado es exactamente el mismo

```nix
let
  inc = x: x + 1;
in
  (inc 2)
```

Definimos una función cuyo parámetro de entrada es un diccionario que tiene los atributos a y b que son números. La función lo que hace es sumar el atributo `a` al `b`. Para poder utilizarla hay que definir también un valor, y luego aplicamos la función a ese valor

```nix
let 
  f = {a, b}: a + b;
  v = {a=1; b=2;};
in
  f v
```
Devuelve el valor `3`

Se pueden introducir valores por defecto con el operador `?`

```nix
let 
  f = {a, b ? 0}: a + b;
  v = {a=1;};
in
  f v
```

Devuelve `1`. El objeto v no tiene definido el atributo `b` por lo que se crea uno con el valor 0

## Operaciones primitivas

Las operaciones primitivas están incorporadas en nix, y se utilizan a partir del objeto `builtins`. No es más que un diccionario cuyos atributos son funciones. Lo podemos ver con el intérprete:

```nix
nix-repl> builtins
{
  abort = «primop abort»;
  add = «primop add»;
  addDrvOutputDependencies = «primop addDrvOutputDependencies»;
  addErrorContext = «primop addErrorContext»;
  all = «primop all»;
  any = «primop any»;
  appendContext = «primop appendContext»;
  attrNames = «primop attrNames»;
  attrValues = «primop attrValues»;
  baseNameOf = «primop baseNameOf»;
  bitAnd = «primop bitAnd»;
  bitOr = «primop bitOr»;
  bitXor = «primop bitXor»;
  break = «primop break»;
  builtins = «repeated»;
  catAttrs = «primop catAttrs»;
  ceil = «primop ceil»;
  compareVersions = «primop compareVersions»;
  concatLists = «primop concatLists»;
  concatMap = «primop concatMap»;
  concatStringsSep = «primop concatStringsSep»;
  convertHash = «primop convertHash»;
  currentSystem = "x86_64-linux";
  currentTime = 1779349704;
  deepSeq = «primop deepSeq»;
  derivation = «lambda @ «nix-internal»/derivation-internal.nix:30:1»;
  derivationStrict = «primop derivationStrict»;
  dirOf = «primop dirOf»;
  div = «primop div»;
  elem = «primop elem»;
  elemAt = «primop elemAt»;
  false = false;
  fetchGit = «primop fetchGit»;
  fetchMercurial = «primop fetchMercurial»;
  fetchTarball = «primop fetchTarball»;
  fetchTree = «primop fetchTree»;
  fetchurl = «primop fetchurl»;
  filter = «primop filter»;
  filterSource = «primop filterSource»;
  findFile = «primop findFile»;
  flakeRefToString = «primop flakeRefToString»;
  floor = «primop floor»;
  foldl' = «primop foldl'»;
  fromJSON = «primop fromJSON»;
  fromTOML = «primop fromTOML»;
  functionArgs = «primop functionArgs»;
  genList = «primop genList»;
  genericClosure = «primop genericClosure»;
  getAttr = «primop getAttr»;
  getContext = «primop getContext»;
  getEnv = «primop getEnv»;
  getFlake = «primop getFlake»;
  groupBy = «primop groupBy»;
  hasAttr = «primop hasAttr»;
  hasContext = «primop hasContext»;
  hashFile = «primop hashFile»;
  hashString = «primop hashString»;
  head = «primop head»;
  import = «primop import»;
  intersectAttrs = «primop intersectAttrs»;
  isAttrs = «primop isAttrs»;
  isBool = «primop isBool»;
  isFloat = «primop isFloat»;
  isFunction = «primop isFunction»;
  isInt = «primop isInt»;
  isList = «primop isList»;
  isNull = «primop isNull»;
  isPath = «primop isPath»;
  isString = «primop isString»;
  langVersion = 6;
  length = «primop length»;
  lessThan = «primop lessThan»;
  listToAttrs = «primop listToAttrs»;
  map = «primop map»;
  mapAttrs = «primop mapAttrs»;
  match = «primop match»;
  mul = «primop mul»;
  nixPath = [ ... ];
  nixVersion = "2.34.7";
  null = null;
  parseDrvName = «primop parseDrvName»;
  parseFlakeRef = «primop parseFlakeRef»;
  partition = «primop partition»;
  path = «primop path»;
  pathExists = «primop pathExists»;
  placeholder = «primop placeholder»;
  readDir = «primop readDir»;
  readFile = «primop readFile»;
  readFileType = «primop readFileType»;
  removeAttrs = «primop removeAttrs»;
  replaceStrings = «primop replaceStrings»;
  scopedImport = «primop scopedImport»;
  seq = «primop seq»;
  sort = «primop sort»;
  split = «primop split»;
  splitVersion = «primop splitVersion»;
  storeDir = "/nix/store";
  storePath = «primop storePath»;
  stringLength = «primop stringLength»;
  sub = «primop sub»;
  substring = «primop substring»;
  tail = «primop tail»;
  throw = «primop throw»;
  toFile = «primop toFile»;
  toJSON = «primop toJSON»;
  toPath = «primop toPath»;
  toString = «primop toString»;
  toXML = «primop toXML»;
  trace = «primop trace»;
  traceVerbose = «primop traceVerbose»;
  true = true;
  tryEval = «primop tryEval»;
  typeOf = «primop typeOf»;
  unsafeDiscardOutputDependency = «primop unsafeDiscardOutputDependency»;
  unsafeDiscardStringContext = «primop unsafeDiscardStringContext»;
  unsafeGetAttrPos = «primop unsafeGetAttrPos»;
  warn = «primop warn»;
  zipAttrsWith = «primop zipAttrsWith»;
}

nix-repl> 
```

Por ejemplo, vamos a ver la función `builtins.toString`

```nix
nix-repl> builtins.toString
«primop toString»

nix-repl>
```

Devuelve una función de tipo `primop` (primitive operations)

La probamos añadiendo un valor a su derecha:

```nix
nix-repl> builtins.toString 2
"2"

nix-repl>
```

## Import

Se trata de una función **primitiva**, PERO es accesible globalmente. No está en `builtins`

```nix
nix-repl> import
«primop import»

nix-repl>
```

Import es **una función** que toma un **path** como parámetro. Este path debe ser una función nix en el sistema real, que se abre, se evalúa y se devuelve su valor

Por ejemplo, vamos a crear el archivo `test.nix` que contiene la expresión `1+2`. Lo importamos con `import`. El resultado que obtenemos es `3`:

```nix
obijuan@JANEL:~/test$ echo 1+2 > test.nix
obijuan@JANEL:~/test$ nix repl 
Nix 2.34.7
Type :? for help.
nix-repl> ./test.nix       
/home/obijuan/test/test.nix

nix-repl> import ./test.nix
3

nix-repl>
```

## pkgs.lib

No sólo están las funciones primitivas definidas en `builtins` (que están programadas en C++). Hay más funciones, creadas en el lenguaje nix, que están accesibles desde `pkgs.lib`

Ya sabemos lo que hace `import` y también conocemos `<nixpkgs>`. Cuando llamamos a la función `import` pasándole como argumento `<nixpkgs>` se abre el fichero `default.nix` de ese directorio, se evalúa y se devuelve el resultado, que no es más que otra función:

```nix
nix-repl> import <nixpkgs>
«lambda @ /nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs/pkgs/top-level/impure.nix:12:1»

nix-repl> 
```

Esa función es la que da acceso al objeto raiz de nixpkgs que llamamos `pkgs`. Hay que pasarle un diccionario como parámetro (aunque de momento vacío)

Esto nos devuelve el objeto `pkgs` QUE ES ENORME!! NO EJECUTAR!!!

```nix
let 
  pkgs = import <nixpkgs> {};
in
  pkgs
```

Esto define `pkgs` que es un **diccionario** que contiene acceso TODOS los paquetes nix, así como a más cosas, entre ellas funciones auxiliares. Vamos a probarlo con el paquete `cowsay`

```bash
let 
  pkgs = import <nixpkgs> {};
in
  pkgs.cowsay
```

Si lo probamos obtenemos esto:

```bash
nix-repl> let 
        >   pkgs = import <nixpkgs> {};
        > in
        >   pkgs.cowsay
«derivation /nix/store/nnib1c8slv77i6l515h5mqak7s6lzknz-cowsay-3.8.4.drv»

nix-repl>
```

```nix
let 
  pkgs = import <nixpkgs> {};
in
  pkgs.lib
```

Esto nos devuelve el diccionario con TODAS las funciones accesibles:

```nix
nix-repl> let 
        >   pkgs = import <nixpkgs> {};
        > in
        >   pkgs.lib
{
  add = «primop add»;
  addContextFrom = «lambda addContextFrom @ /nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs/lib/strings.nix:1690:20»;
  addDrvOutputDependencies = «primop addDrvOutputDependencies»;
  addErrorContext = «primop addErrorContext»;
  addMetaAttrs = «lambda addMetaAttrs @ /nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs/lib/meta.nix:58:5»;
  all = «primop all»;
[...]
zipLists = «lambda zipListsWith @ /nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs/lib/lists.nix:1060:8»;
  zipListsWith = «lambda zipListsWith @ /nix/store/xpwar73qvvqhq21a50r0j7lix76k8yf3-nixpkgs/nixpkgs/lib/lists.nix:1060:5»;
}

nix-repl>
```

Las funciones de la librería están jerarquizadas. Hay categorías para acceder a ellas. Una categoría es `strings` que contiene el diccionario con todas las funciones relacionadas con cadenas, como por ejmplo `toUpper` que pasa a mayúsculas

```nix
let
  pkgs = import <nixpkgs> {};
in
  pkgs.lib.strings.toUpper "hola"
```

Devuelve el valor `"HOLA"`

## Path reales y nix

Sabemos que podemos crear cualquier "path", exista o no en el sitema

```nix
nix-repl> ./mi_path/que/no/existe
/home/obijuan/test/mi_path/que/no/existe

nix-repl>
```

Sin embargo, cuando usamos una **interpolación de cadenas** que incluyen un path, sí se lee el path real, y se produce un error en caso de que NO exista

```nix
nix-repl> "${./mi_path/que/no/existe}"
error: path '/home/obijuan/test/mi_path/que/no/existe' does not exist

nix-repl>
```

Probamos ahora con el fichero `hola.nix` que sí existe (lo hemos creado antes)

```bash
obijuan@JANEL:~/test$ cat hola.nix 
hola
obijuan@JANEL:~/test$ nix repl 
Nix 2.34.7
Type :? for help.
nix-repl> "${./hola.nix}"
"/nix/store/s5dml9977m3v77r0w4d7q0bbb8kb5l57-hola.nix"

nix-repl>
```

Esto crea un fichero real en `/nix/store`. El fichero hola.mix se ha copiado en `/nix/store` y se añade el prefijo de su hash, que se crea a partir del contenido. Esto permite garantizar su integridad: sólo se trabaja con los ficheros conocidos y no manipulados

## Derivaciones

Las derivaciones son objetos especiales, que se encargan de **construir** ficheros. Todavía no tengo claro el concepto. Pero por ejemplo, los paquetes son **derivaciones** porque generan que aparezcan ciertos ficheros ejecutables

```nix
let
  pkgs = import <nixpkgs> {};
in pkgs.cowsay
```

Al probarlo obtenemos esto:

```
«derivation /nix/store/nnib1c8slv77i6l515h5mqak7s6lzknz-cowsay-3.8.4.drv»
```

Si lo metemos en una **interpolación de cadenas**, se genera el objeto real a construir

```nix
let
  pkgs = import <nixpkgs> {};
in "${pkgs.cowsay}"
```

Aparece el fichero real `"/nix/store/wsw4683vdq840nk7v60cgxx1mh7b4vzb-cowsay-3.8.4"`


## Probando la shell

Para usar la shell primero hay que crearla, eso se hace llamando a la derivación "mkShellNoCC". Como parámetro se le pasan los paquetes a meter en la shell (que son otras derivaciones) y el comando a ejecutar

```nix
let
  pkgs = import <nixpkgs> {};
in
  pkgs.mkShellNoCC {
    packages = [ pkgs.cowsay ];
    shellHook = ''
      cowsay hola...
    '';
  }
```

Si lo ejecutamos desde `nix repl` nos devuelve la derivación direactamente:

`«derivation /nix/store/9cg3aafxl75bm3lbqssgv049acdnzyms-nix-shell.drv»
`

Lo que todavía no sé es como ejecutar esa derivación desde `nix repl`, que seguro que se puede. Lo que sí podemos es guardarlo en un fichero como `mi_shell.nix` y ejecutarlo con `nix-shell`

```bash
obijuan@JANEL:~/Develop/Learn-nix/wiki/04-shell$ nix-shell mi_shell.nix 
these 38 paths will be fetched (25.8 MiB download, 141.9 MiB unpacked):
  /nix/store/bifwnk7bvspj2mqc1w7dcydz8lkvfy1q-acl-2.3.2
  /nix/store/sl325r3s6d4gl9lmr2hwg2wgp2m0qs7c-attr-2.5.2
  /nix/store/i27rhb3nr65rkrwz36bchkwmav6ggsmn-bash-5.3p9
  /nix/store/4bwbk4an4bx7cb8xwffghvjjyfyl7m2i-bash-interactive-5.3p9
  /nix/store/2amncb4zvr32gm5d2i8m6gz29c02cn61-bzip2-1.0.8
  /nix/store/zj6r42syyswkhrr174bzppj3n7xhq936-bzip2-1.0.8-bin
  /nix/store/jjxngswsb214vb58qx485jhmilf0kxxy-coreutils-9.10
  /nix/store/wsw4683vdq840nk7v60cgxx1mh7b4vzb-cowsay-3.8.4
  /nix/store/hx084k7pgz4n0vgkvil9gbcnl8y6p1xf-diffutils-3.12
  /nix/store/jw7ki3s7krg2ddq00hb8563bd1i4ddrg-ed-1.22.5
  /nix/store/iscmg3ivhx7z67dz14lrg7p77gnsa4dw-file-5.45
  /nix/store/vhsirn9m1ifmnw5g1qczzhvqkx6lw1if-findutils-4.10.0
  /nix/store/lakv43kv98sl6h0ba6wnyg513mcq61vl-gawk-5.4.0
  /nix/store/si4q3zks5mn5jhzzyri9hhd3cv789vlm-gcc-15.2.0-lib
  /nix/store/wrxyd3k2f4bmh52pr5rpdjxxsm5r2qxm-gcc-15.2.0-libgcc
  /nix/store/fjkx1l5cnskzrqacf08z7i8z17256w0j-glibc-2.42-61
  /nix/store/5yypk94lvsbvskjz5xyav09j5ydxm8za-gmp-with-cxx-6.3.0
  /nix/store/kppfbp4x7mhfz1q5zswavxxxq71v2f7c-gnu-config-2024-01-01
  /nix/store/wf7lr2hf43546jc5kwqh3dbxnpcnw1mn-gnugrep-3.12
  /nix/store/yvrwcs1a45rj8142n0l2w9q9s6akamjr-gnumake-4.4.1
  /nix/store/af4a8i43kc2ss4rnmf0swkk2mprsw6xq-gnused-4.9
  /nix/store/rnvb7bvp53v2dw7pcwh9xb89x5z4rjib-gnutar-1.35
  /nix/store/9lhr1c3l9qzv8pzp3idmii1nwvxxjys3-gzip-1.14
  /nix/store/sgswwrxkhdlfskklqp4gsbi2cskfg07c-libidn2-2.3.8
  /nix/store/i4gg1f526vl5psg5nqniflj4v77vc1kd-libunistring-1.4.2
  /nix/store/0ksa3i39aqkwdrh2q0s1svwymhc1w3dm-libxcrypt-4.5.2
  /nix/store/2iaawa9vbqas51lgpn4cjnnfdv74x8fn-ncurses-6.6
  /nix/store/zj7mxwji29zvj9vl70iip7gw4h6ljfam-patch-2.8
  /nix/store/66lksljlljdd5ppgvfk8g89y8xgqcxd7-patchelf-0.15.2
  /nix/store/khhzkpj9169ydnyg7jjrjx7s5ygdkcas-pcre2-10.46
  /nix/store/xc6nj52vhg4ndmyxw7c5q6iqm8jzrwdm-perl-5.42.0
  /nix/store/47h2ny0j1xbz879a9s7s55fyv3zawr3r-readline-8.3p3
  /nix/store/74ma22y9kdxjvvrrgz3q1dqnm8r4d99d-stdenv-linux
  /nix/store/9vv51km72lpngs6aixxplrr3c88q4c3c-update-autotools-gnu-config-scripts-hook
  /nix/store/xx0z77494lfxr8qjwpck246fry05n3nm-xgcc-15.2.0-libgcc
  /nix/store/hmslvsxvs2ijb7iw5krdckai2im6vp2y-xz-5.8.3
  /nix/store/2nm5c858fh52s6mhcffm07s3biaxys44-xz-5.8.3-bin
  /nix/store/ixhlv41i2wpl84xgjcks061dz4yssbg3-zlib-1.3.2
copying path '/nix/store/kppfbp4x7mhfz1q5zswavxxxq71v2f7c-gnu-config-2024-01-01' from 'https://cache.nixos.org'...
copying path '/nix/store/xx0z77494lfxr8qjwpck246fry05n3nm-xgcc-15.2.0-libgcc' from 'https://cache.nixos.org'...
copying path '/nix/store/wrxyd3k2f4bmh52pr5rpdjxxsm5r2qxm-gcc-15.2.0-libgcc' from 'https://cache.nixos.org'...
copying path '/nix/store/i4gg1f526vl5psg5nqniflj4v77vc1kd-libunistring-1.4.2' from 'https://cache.nixos.org'...
copying path '/nix/store/9vv51km72lpngs6aixxplrr3c88q4c3c-update-autotools-gnu-config-scripts-hook' from 'https://cache.nixos.org'...
copying path '/nix/store/sgswwrxkhdlfskklqp4gsbi2cskfg07c-libidn2-2.3.8' from 'https://cache.nixos.org'...
copying path '/nix/store/fjkx1l5cnskzrqacf08z7i8z17256w0j-glibc-2.42-61' from 'https://cache.nixos.org'...
copying path '/nix/store/jw7ki3s7krg2ddq00hb8563bd1i4ddrg-ed-1.22.5' from 'https://cache.nixos.org'...
copying path '/nix/store/2amncb4zvr32gm5d2i8m6gz29c02cn61-bzip2-1.0.8' from 'https://cache.nixos.org'...
copying path '/nix/store/sl325r3s6d4gl9lmr2hwg2wgp2m0qs7c-attr-2.5.2' from 'https://cache.nixos.org'...
copying path '/nix/store/i27rhb3nr65rkrwz36bchkwmav6ggsmn-bash-5.3p9' from 'https://cache.nixos.org'...
copying path '/nix/store/lakv43kv98sl6h0ba6wnyg513mcq61vl-gawk-5.4.0' from 'https://cache.nixos.org'...
copying path '/nix/store/yvrwcs1a45rj8142n0l2w9q9s6akamjr-gnumake-4.4.1' from 'https://cache.nixos.org'...
copying path '/nix/store/af4a8i43kc2ss4rnmf0swkk2mprsw6xq-gnused-4.9' from 'https://cache.nixos.org'...
copying path '/nix/store/0ksa3i39aqkwdrh2q0s1svwymhc1w3dm-libxcrypt-4.5.2' from 'https://cache.nixos.org'...
copying path '/nix/store/2iaawa9vbqas51lgpn4cjnnfdv74x8fn-ncurses-6.6' from 'https://cache.nixos.org'...
copying path '/nix/store/si4q3zks5mn5jhzzyri9hhd3cv789vlm-gcc-15.2.0-lib' from 'https://cache.nixos.org'...
copying path '/nix/store/hmslvsxvs2ijb7iw5krdckai2im6vp2y-xz-5.8.3' from 'https://cache.nixos.org'...
copying path '/nix/store/ixhlv41i2wpl84xgjcks061dz4yssbg3-zlib-1.3.2' from 'https://cache.nixos.org'...
copying path '/nix/store/khhzkpj9169ydnyg7jjrjx7s5ygdkcas-pcre2-10.46' from 'https://cache.nixos.org'...
copying path '/nix/store/zj6r42syyswkhrr174bzppj3n7xhq936-bzip2-1.0.8-bin' from 'https://cache.nixos.org'...
copying path '/nix/store/bifwnk7bvspj2mqc1w7dcydz8lkvfy1q-acl-2.3.2' from 'https://cache.nixos.org'...
copying path '/nix/store/zj7mxwji29zvj9vl70iip7gw4h6ljfam-patch-2.8' from 'https://cache.nixos.org'...
copying path '/nix/store/iscmg3ivhx7z67dz14lrg7p77gnsa4dw-file-5.45' from 'https://cache.nixos.org'...
copying path '/nix/store/2nm5c858fh52s6mhcffm07s3biaxys44-xz-5.8.3-bin' from 'https://cache.nixos.org'...
copying path '/nix/store/rnvb7bvp53v2dw7pcwh9xb89x5z4rjib-gnutar-1.35' from 'https://cache.nixos.org'...
copying path '/nix/store/wf7lr2hf43546jc5kwqh3dbxnpcnw1mn-gnugrep-3.12' from 'https://cache.nixos.org'...
copying path '/nix/store/9lhr1c3l9qzv8pzp3idmii1nwvxxjys3-gzip-1.14' from 'https://cache.nixos.org'...
copying path '/nix/store/47h2ny0j1xbz879a9s7s55fyv3zawr3r-readline-8.3p3' from 'https://cache.nixos.org'...
copying path '/nix/store/4bwbk4an4bx7cb8xwffghvjjyfyl7m2i-bash-interactive-5.3p9' from 'https://cache.nixos.org'...
copying path '/nix/store/66lksljlljdd5ppgvfk8g89y8xgqcxd7-patchelf-0.15.2' from 'https://cache.nixos.org'...
copying path '/nix/store/5yypk94lvsbvskjz5xyav09j5ydxm8za-gmp-with-cxx-6.3.0' from 'https://cache.nixos.org'...
copying path '/nix/store/jjxngswsb214vb58qx485jhmilf0kxxy-coreutils-9.10' from 'https://cache.nixos.org'...
copying path '/nix/store/vhsirn9m1ifmnw5g1qczzhvqkx6lw1if-findutils-4.10.0' from 'https://cache.nixos.org'...
copying path '/nix/store/hx084k7pgz4n0vgkvil9gbcnl8y6p1xf-diffutils-3.12' from 'https://cache.nixos.org'...
copying path '/nix/store/xc6nj52vhg4ndmyxw7c5q6iqm8jzrwdm-perl-5.42.0' from 'https://cache.nixos.org'...
copying path '/nix/store/74ma22y9kdxjvvrrgz3q1dqnm8r4d99d-stdenv-linux' from 'https://cache.nixos.org'...
copying path '/nix/store/wsw4683vdq840nk7v60cgxx1mh7b4vzb-cowsay-3.8.4' from 'https://cache.nixos.org'...
 _________
< hola... >
 ---------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||

[nix-shell:~/Develop/Learn-nix/wiki/04-shell]$
```

Ahí es donde se ve que es una derivación. Se han generado un montón de cosas para ejecutar `cowsay` desde la shell!!!

## Recapitulando

Con esto me hago una idea del lenguaje nix... más o menos lo entiendo, aunque todavía hay muchas cosas que se me escapan. Voy a pasar a la siguiente parte del tutorial, para trabajar con ejemplos reales: https://nix.dev/tutorials/packaging-existing-software

## Creando paquetes

En el tutorial proponen constuir primero el "hello world" de gnu. Lo he compilado primero a mano, y después con nix. Es sorprendentemente fácil! Primero creamos el script `hello.nix` que contiene la instrucciones para la construcción de este paquete

* **Fichero**: hello.nix

```nix
# Paquete para construir el ejecutable hello de gnu

#-- Funcion a la que se le pasa un objeto con dos atributos
#-- stdenv y fetchzip. La llamada a esta funcion la realiza
#-- pkgs.callPackage
{
  stdenv,
  fetchzip,
}:

#-- Construir el paquete hello
stdenv.mkDerivation {
  pname = "hello";
  version = "2.12.1";

  #-- Las fuentes se bajan de la url indicada
  #-- Se incluye el hash para verificar que es el paquete correcto
  src = fetchzip {
    url = "https://ftp.gnu.org/gnu/hello/hello-2.12.1.tar.gz";
    sha256 = "sha256-1kJjhtlsAkpNB7f6tZEs+dbKd8z7KoNHyDHEJ0tmhnc=";
  };
}
```

Se trata de una función que devuelve una **derivación**. En los parámetros de la derivación se indica cómo construir. En este caso se usa la función `fetchzip` que se baja un fichero .zip, lo descomprime y lo construye!

Esta función la llamamos desde el script `default.nix`:

```nix
#-- Fichero que se evalua al ejecutar nix-build
let
  pkgs = import <nixpkgs> {};
in
#-- Devuelve un objeto con el atributo hello
#-- Este atributo se usa para construir el paquete hello
#-- Las instrucciones de construccion estan en el fichero hello.nix
{
  hello = pkgs.callPackage ./hello.nix { };
}
```

Devuelve un objeto que tiene un único atributo: hello, que se genera llamando a la función definida en hello.nix, que construye el paquete

Lo construimos con este comando: `nix-build -A hello`. El parámetro -A indica **atributo**

El resultado es que aparece el link `result`. Ahí se ha instalado el paquete. El ejecutable es, por tanto, `result/bin/hello`

```nix
obijuan@JANEL:~/Develop/Learn-nix/wiki/05-hello$ ls
default.nix  hello.nix
obijuan@JANEL:~/Develop/Learn-nix/wiki/05-hello$ nix-build -A hello
/nix/store/f067qcs936r8bk2p06z74sffjqzk0lpy-hello-2.12.1
obijuan@JANEL:~/Develop/Learn-nix/wiki/05-hello$ ls
default.nix  hello.nix  result
obijuan@JANEL:~/Develop/Learn-nix/wiki/05-hello$ ./result/bin/hello 
Hello, world!
obijuan@JANEL:~/Develop/Learn-nix/wiki/05-hello$ 
```

## Paquete hello en la shell

Ahora queremos tener un entorno en la shell, donde esté accesible el ejecutable `hello` anterior. Creamos el archivo `shell.nix` como el siguiente. El fichero `hello.nix` es el mismo!!

```nix
let
    pkgs = import <nixpkgs> {};

    #-- Construir el paquete hello
    hello = pkgs.callPackage ./hello.nix { };
in
    #-- Abrir una shell
    pkgs.mkShellNoCC {

        #-- Paquetes a utilizar dentro de la shell
        packages = [ pkgs.cowsay hello ];

        #-- Comandos a ejecutar al arrancar la shell
        shellHook = ''
            cowsay hola...
            hello
        '';
    }
```

Al ejecutarlo esto es lo que obtenemos:

```bash
obijuan@JANEL:~/Develop/Learn-nix/wiki/06-hello-shell$ nix-shell 
 _________
< hola... >
 ---------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
Hello, world!

[nix-shell:~/Develop/Learn-nix/wiki/06-hello-shell]$ which hello
/nix/store/f067qcs936r8bk2p06z74sffjqzk0lpy-hello-2.12.1/bin/hello

[nix-shell:~/Develop/Learn-nix/wiki/06-hello-shell]$
```

El paquete hello está accesible desde la shell porque está metido en el path. Físicamente se encuentra en el fichero correspondiente en `nix/store`, dentro de `bin`

## Paquete python hola

Repito lo mismo pero con un ejemplo hola mundo en python, que se encuentra en el fichero `hola.py`

El paquete para construir el ejecutable está en `hola.nix`:

```nix
{ pkgs ? import <nixpkgs> {} }:

#-- Crear ejecutable llamado hola, a partir de ./hola.py
pkgs.writers.writePython3Bin "hola" {} (builtins.readFile ./hola.py)
```
En este caso está hecho como una **función** que recibe como parámetros pkgs, y en caso de no proporcionárselo utiliza por defecto el de siempre. Esta es la forma típica de hacerlo

La función devuelve una **derivación** que se genera construyendo el ejecutable `hola` a partir del fichero principal `hola.py`

Y de manera mágica ya está!!!

```bash
obijuan@JANEL:~/Develop/Learn-nix/wiki/07-hola-python$ nix-shell 
Probando...

[nix-shell:~/Develop/Learn-nix/wiki/07-hola-python]$ hola
¡Hola mundo desde un paquete nativo de Nix!

[nix-shell:~/Develop/Learn-nix/wiki/07-hola-python]$ 
```

## Ejemplo: paquete icat

Vamos a crear un paquete para la herramienta icat, que se encuentra en github: https://github.com/atextor/icat

Seleccionamos la última versión (el último commit) que tiene un sha de: 1vv6w8nqmjbladmimmiyq98szw2ihdi46b0bzlwjwj5rgbcps7qq. Este código se ha obtenido directamente del identificador del commit

De esa versión tenemos que localizar el fichero .zip a bajar, cuya URL es: https://github.com/atextor/icat/archive/826325a1daaba3a7c7c20609f046112f7cc8e37b.zip

Necesitamos conocer su hash. Para ello utilizamos el comando `nix-prefetch-url`:

```bash
nix-prefetch-url --unpack https://github.com/atextor/icat/archive/826325a1daaba3a7c7c20609f046112f7cc8e37b.zip --type sha256
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-nix/wiki/08-icat$ nix-prefetch-url --unpack https://github.com/atextor/icat/archive/826325a1daaba3a7c7c20609f046112f7cc8e37b.zip --type sha256
path is '/nix/store/ms0cdz5l2ji4y07zzca2f43d451lkmz7-826325a1daaba3a7c7c20609f046112f7cc8e37b.zip'
1vv6w8nqmjbladmimmiyq98szw2ihdi46b0bzlwjwj5rgbcps7qq
obijuan@JANEL:~/Develop/Learn-nix/wiki/08-icat$ 
```
Con ello ya podemos crear el fichero `icat.nix`:

```nix
{
  stdenv,
  fetchFromGitHub,
  pkg-config,
  imlib2,
  libx11
}:

stdenv.mkDerivation {
  pname = "icat";
  version = "v0.5";

  src = fetchFromGitHub {
    owner = "atextor";
    repo = "icat";
    rev = "826325a1daaba3a7c7c20609f046112f7cc8e37b";
    sha256 = "1vv6w8nqmjbladmimmiyq98szw2ihdi46b0bzlwjwj5rgbcps7qq";
  };

  buildInputs = [ pkg-config imlib2 libx11 ];

  #-- No tiene make install. La fase instalacion la implementamos
  #-- a pelo, copiando el ejecutable en el directorio de salida
  installPhase = ''
    mkdir -p $out/bin
    cp icat $out/bin
  '';
}
```

Se va generando poco a poco. A medida que aparecen errores en la compilación porque faltan dependencias, se añaden. Como esta herramienta NO tiene un `make install`, es necesario incluir instrucciones de instalación con `installPhase`. Simplemente se copia el ejecutable `icat` en el directorio de salida

Creamos este fichero `default.nix`:

```nix
# default.nix
let
  pkgs = import <nixpkgs> {};
in
{
  hello = pkgs.callPackage ./hello.nix { };
  icat = pkgs.callPackage ./icat.nix { };
}
```

Ahora construimos el atributo `icat`: `nix-build -A icat`
Al finalizar sale esto:

```bash
obijuan@JANEL:~/Develop/Learn-nix/wiki/08-icat$ nix-build -A icat
[...]
/nix/store/08npn00i7n1j5rw7yqm60rxsw578sv6v-icat-v0.5
obijuan@JANEL:~/Develop/Learn-nix/wiki/08-icat$ 
```

Este es el fichero `nix-shell.nix`:

```nix
let
    pkgs = import <nixpkgs> {};

    #-- Construir el icat
    icat = pkgs.callPackage ./icat.nix { };
in
    #-- Abrir una shell
    pkgs.mkShellNoCC {

        #-- Paquetes a utilizar dentro de la shell
        packages = [ icat ];

        #-- Comandos a ejecutar al arrancar la shell
        shellHook = ''
           echo "Probando..."
           icat sample.png
        '';
    }
```

Lo ejecutamos para probarlo:

![](https://github.com/Obijuan/Learn-nix/blob/main/wiki/images/2026-05-21_02-icat.png)  

Esta es al segunda vez que se ejecuta. En la primera aparecen todas las compilaciones necesarias

## hello nativo en la shell

Este es otro ejemplo hola mundo muy sencillo donde se genera el script hello que imprime el mensaje "Hola mundo!", pero implementado en la shell

* **Fichero**: hello.nix

```nix
let
  pkgs = import <nixpkgs> { };
in
pkgs.callPackage ./hello.nix { }
```

* **Fichero**: default.nix

```nix
let
  pkgs = import <nixpkgs> { };
in
pkgs.callPackage ./hello.nix { }
```

Lo construimos: `nix-build`

```bash
obijuan@JANEL:~/Develop/Learn-nix/wiki/09-bash-script$ nix-build 
/nix/store/mlw9g7p5dnfh8446iglbp11qzv54357n-hello
obijuan@JANEL:~/Develop/Learn-nix/wiki/09-bash-script$ ls
default.nix  hello.nix  result
obijuan@JANEL:~/Develop/Learn-nix/wiki/09-bash-script$ ./result/bin/hello 
Hello, world!
obijuan@JANEL:~/Develop/Learn-nix/wiki/09-bash-script$ cat ./result/bin/hello 
#!/nix/store/i27rhb3nr65rkrwz36bchkwmav6ggsmn-bash-5.3p9/bin/bash
echo "Hello, world!"

obijuan@JANEL:~/Develop/Learn-nix/wiki/09-bash-script$ 
```

Me he quedado por esta parte del tutorial: https://nix.dev/tutorials/working-with-local-files

# TODO

* https://blog.adrianistan.eu/primeros-pasos-nix-linux-funcional/


