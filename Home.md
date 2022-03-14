* html converted to JavaScript code called jsx using **Babel**
* Every Component should start with **capital letter**
* Every File/Module Can have only one default and multiple other component.
>  	the default component are written eg : 
			import FirstComponent , {SecondComponent} from './FirstComponent';
1.  FirstComponent is defined 'export default'
1.  There can be only one default allowed in a [file or module]
***

* in JSX code -> If you put JavaScript code use curly braces {}
* in JSX before using 'this'  it is necessary to write super() in constructor
* this.state = {coutner:0} -> this is the way to initialize the state in constructor
* to update the state we use this.setState({counter:this.state.counter+1}) 
* to bind  'this' with increment method we have to write following code in constructor : 
<pre>
         this.increment = this.increment.bind(this);
</pre>
   To avoid above bind method we can use arrow function
<pre>
   increment = () => {
     this.setState({counter: this.state.counter +1 })
   }
</pre>
* React Maintain Virtual Dom -> So when state change it find the diff and update exactly that dom element
