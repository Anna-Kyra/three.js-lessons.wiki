## Modules
De file is nu veel te lang. Beter om het uit elkaar te zetten en met modules te werken die je later kan importeren in de main js file

create -> test.js file

export default 'Hello modules'
> in test.js

import test from './test.js'

console.log(test)
> in script.js

export default 'Hello modules'

export default () => {
    console.log('Hello modules')
}

export default {
    hello: 'modules'
}
> kan het op verschillende manier exporteren

const somethingToExport = {
    hello: 'modules'
}

export default somethingToExport
> je kan het ook eerst als een variabelen zetten en daarna exporteren aanroepen

const oneThing = {
    hello: 'modules'
}

const anotherThing = () => {
    console.log('Hi!')
}

export { oneThing, anotherThing }
> zo doe je meerdere (! moet dan wel export zijn ipv export default)

Dit kan je ook doe nmet tree.js en andere libraries

## Classes
class HelloClass {}
> Zo maak je een class aan, camelCase is recomended

Robto:
class Robot {}

const robot = new Robot()
console.log(robot)
> Een robot variable is een instance van een class

class Robot {}

const wallE = new Robot()
const ultron = new Robot()
const astroBoy = new Robot()
> je kan meerdere instances maken voor de robot

Methods:
class Robot {
    sayHi(){
        console.log('hello!')
    }
}

const wallE = new Robot()
const ultron = new Robot()
const astroBoy = new Robot()

ultron.sayHi()
astroBoy.sayHi()

> je kan functions in de class zetten zodat het werkt op alle variabelen die die class gebruiken

class Robot {
    constructor() {
        console.log('Thank you creator')
    }

    sayHi() {
        console.log('hello!')
    }
}
> De method constructor wordt automatisch gecalled

Parameters:
const wallE = new Robot('wallE')
const ultron = new Robot('Ultron')
const astroBoy = new Robot('Astro Boy')
> Je kan parameters meegeven aan de variabelen van de class

constructor(name) {
        console.log(`I am ${name}. Thank you creator`)
    }
> zo kan je het dan gebruiken als event bv met de constructor

class Robot {
    constructor(name) {
        this.name = name

        console.log(`I am ${this.name}. Thank you creator`)
    }

    sayHi() {
        console.log(`Hello! My name is ${this.name}`)
    }
}
> zo kan je de properties saven om later voor andere dingen te gebruiken

class Robot {
    constructor(name, legs) {
        this.name = name
        this.legs = legs

        console.log(`I am ${this.name}. Thank you creator`)
    }

    sayHi() {
        console.log(`Hello! My name is ${this.name}`)
    }
}

const wallE = new Robot('wallE', 0)
const ultron = new Robot('Ultron', 2)
const astroBoy = new Robot('Astro Boy', 2)

ultron.sayHi()
astroBoy.sayHi()

if(ultron.legs >= 2) {
    console.log('yep')
}
> je kan zo ook meerdere properties geven aan een class

constructor(name, legs) {
        this.name = name
        this.legs = legs

        console.log(`I am ${this.name}. Thank you creator`)

        this.sayHi()
    }
> Je kan ook de sayHi() function in de construtor doen bv en dan doet ie het ook

Inheritance:
inheritance is een class aanmakenbased op een andere class

class FlyingRobot extends Robot {
    takeOff() {
        console.log(`Have a good flight ${this.name}`)
    }
    land() {
        console.log(`Welcome back ${this.name}`)
    }
}

const wallE = new Robot('wallE', 0)
const ultron = new FlyingRobot('Ultron', 2)
const astroBoy = new FlyingRobot('Astro Boy', 2)

ultron.land()
> Dit is hoe de inheritance class werkt.
De land en takoff function werkt bij ultron en Astro Boy, maar niet met tWallE

class FlyingRobot extends Robot {
    sayHi() {
        console.log('iets anders')
    }

    takeOff() {
        console.log(`Have a good flight ${this.name}`)
    }
    land() {
        console.log(`Welcome back ${this.name}`)
    }
}
> bij inheritance classes override die functions die in de main class is gezet en is veranderd in d inheritance class

constructor() {
        super()
    }
> om de constructor te overriden moet je de super() function toevoegen.

constructor(name, legs) {
        super(name, legs)
    }
> je moet wel de zelfde events toevoegen ook bij de super function anders werkt die niet

De super function gefereerd dus naar de base class.

    constructor(name, legs) {
        super(name, legs)

        super.sayHi()
    }
> met de super.sayHi() aanroepen gebruikt die de sayHi() function van de base class.
Meestal doe je dit niet, want het is verwarrend

## Structuring our project
In Robot.js file:
export default class Robot { //het is 1 ding dus daarom default
    constructor(name, legs) {
        this.name = name
        this.legs = legs

        console.log(`I am ${this.name}. Thank you creator`)

        this.sayHi()
    }

    sayHi() {
        console.log(`Hello! My name is ${this.name}`)
    }
}
> moet met default export, want het is 1 ding

In FlyingRobot.js file:
import Robot from './Robot.js' // roept base class Robot aan dus daarom exporteren.

export default class FlyingRobot extends Robot {
    constructor(name, legs) {
        super(name, legs)

        super.sayHi()
    }

    sayHi() {
        console.log(`Hello my name is ${this.name} and I am a flying robot.`)
    }

    takeOff() {
        console.log(`Have a good flight ${this.name}`)
    }
    land() {
        console.log(`Welcome back ${this.name}`)
    }
}
> hierbij roept de inhitence class de base class Robot aan doem moet hierbij geimporteerd worden

In script.js:
import Robot from './Robot.js'
import FlyingRobot from './FlyingRobot.js'

const wallE = new Robot('wallE', 0)
const ultron = new FlyingRobot('Ultron', 2)
const astroBoy = new FlyingRobot('Astro Boy', 2)

ultron.land()

if(ultron.legs >= 2) {
    console.log('yep')
}

console.log(wallE.name)
> Importeer de fils en doe de handelingen

Zo maak je dus componenten met js dingen

## Experience class
Goed om alles in 1 class te zetten. Bruno noemt het meestal Expeerience

- Maak map aan met Experience naam
- Maak Experience.js file aan in de map

Experience.js:
export default class Experience {
    constructor() {
        console.log('hi')
    }
}

script.js:
import Experience from "./Experience/Experience.js";

const experience = new Experience()

export default class Experience {
    constructor() {
        // Global access
        window.experience = this

        console.log('hi')
    }
}
> Zo kan je de epxerience right in de console access.
Om dit te doen kan je de instance in de window bij de constructor zetten.
Dit wordt niet graag gedaan.
Als je meerdere experiences hebt wordt het override

Canvas:
const experience = new Experience(document.querySelector('canvas.webgl'))
> queryselector canvas in scrpit.js

    constructor(canvas) {
        // Global access
        window.experience = this

        // Option
        this.canvas = canvas
        console.log(this.canvas)
    }
> Canvas aanroepen in constructor
