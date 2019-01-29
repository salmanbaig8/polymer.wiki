Declare Component
Declare the Component template
Reuse the component in our webpage
#Demo for Angular2 component declaration
https://plnkr.co/edit/zYDDOfqSPTbfw4nPnzlU?p=preview

 <body>
      
      <hello-element></hello-element>     ------> Component Instance
      
      <dom-module id="hello-element">      {
        <template>Hello there</template>   -----> Component Template Declaration
      </dom-module>                        }
      
      <script>                             {
        HTMLImports.whenReady(function(){
          Polymer({
            is: "hello-element"               -----> Component Declaration
          })
        })
      </script>                            }
      
    </body>