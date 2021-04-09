Kotlin is a functional language and has support high-level functions. You can pass functions as a parameter.

Strategy pattern:

     calculateResult(1, 2) {print(it) }

     calculateResult(1, 2, {s -> print(s) })
    
     calculateResult(1, 2, {print(it) })

     calculateResult(1, 2) {s -> print(s) }

     calculateResult(1, 2, ::print)

      
Here is the Fibonacci code example with Java-like realization and with the Strategy pattern realization

<pre><code>
package rsk

fun main(args: Array<String>) {
  var program = Program()
  program.fibonacciOld(8, opject: Process{
    override fun execute(value: Int) {
      println(value)
    }
  } )
  program.fibonacci(8, {println(it)})
  program.fibonacci(8) {println(it)}
  program.fibonacci(8) {println(it)}
  program.fibonacci(8, ::println)

  calculateResult(1, 2) {print(it) }
  calculateResult(1, 2, {s -> print(s) })
  calculateResult(1, 2) {s -> print(s) }
}

interface Process {
  fun execute(value: Int)
}

class Program {
  fun fibonacci(limit: Int, action: (Int) -> Unit/*return void*/) {
    var prev = 0
    var prevprev = 0
    var current = 1

    for (i: Int in 1..limit) {
      action(current)

      var temp = current
      prevprev = prev
      prev = temp
      current = prev + prevprev
    }
  }

  fun fibonacciOld(limit: Int, action: Process) {
    var prev = 0
    var prevprev = 0
    var current = 1

    for (i: Int in 1..limit) {
      action.execute(current)

      var temp = current
      prevprev = prev
      prev = temp
      current = prev + prevprev
    }
  }
}
</code></pre>
