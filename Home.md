**Welcome to learn Kotlin wiki!

var - create variable
val - create constant variable

val question:Question = Question() //create object in class Question, notice Kotlin not have new keyboard

val Answer:String? = null // ? allow to initialize with null

***Object Oriented part 
In Kotlin by default functions Packages and Classes are public

Constructor initializer

example1
open class Person(name:String) {
    val name: String  
       init: {
       this.name = name
    }
} 

example2
open class Person(name:String) {
    val name = name 
} 