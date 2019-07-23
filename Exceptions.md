XMachine and its components support custom exception handling. Rather than throwing every exception, which aborts methods up the stack until it is caught, you can choose to specify an exception handler (an `Action<Exception>`).

`XDomain.Global.ExceptionHandler = (e) => Console.WriteLine(e.ToString());`