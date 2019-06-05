# Dependencias do node_modules dentro da pasta do indecision-app
`yarn install`

# Babel-watch command
`babel src/app.js --out-file=public/scripts/app.js --presets=env,react --watch `

# Live server (inside indecision folder)
`live-server public`

# Aula 21:
`babel src/playground/built-it-visible.js --out-file=public/scripts/app.js --presets=env,react --watch `

# Ponto de exclamação antes de um valor não boolean para transformar em boolean (ex: undefined):
`!!undefined -> false`

# class -> definição -> render -> return

# Classes
Dentro das classes:

1. Construtor : onde faz os bind das funções FORA do construtor, e faz super(props).
2. Funções/Métodos.
3. render () { jsx }
