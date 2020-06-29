## Progressive Enhancement


**Progressive Enhancement** (PE) is the principle of starting with strong foundation and then adding enhancements to it so the User-Agent can handle the improved experience.

**User-Agent** is a program in the HTML which is able to identify the visiting device. 

Progressive Enhancement means is that that application should work on any device. My teacher used to say if it doesn't work on a Kindle, it is not a good application. 

Because of PE a lot of users with old technologie will still be able to visit websites. It is not a must to have to most advanced tech.

When users have a more advanced device, You are able to create a more enjoyable handling by adding features for the application and you will have a better experience exploring the application than normal. The device of the user is capable to check what to device is able to support, for instance Css and Javascript.


That's why with PE you have 3 layers where you work in.

1. Html
2. Html + Css
3. Html + Css + Js


### Html 
The first layer which is clean, because of the semantic Html.

```html
<main>
      <form action="registration" id="registration" method="POST">
           <fieldset class="reg-con-1"> 
                <h2>Credentials</h2>
                <label for="email">Email</label>
                <input type="email" required name="email" id="email" minlength="6" maxlength="60" placeholder="test@hotmail.com">
                <label for="password">Password</label>
                <input type="password" required name="password" id="password" minlength="6" placeholder="Minimum 6 characters">
           </fieldset>
      </form>
</main>
```

### Css
The second layer which allows visual display for presentation.
```css
form {
  width: 360px;
  height: 420px;
  display: block;
  background-color: #f5f1df;
  top: 50%;
  left: 50%;
  position: absolute;
  transform: translate(-50%,-50%);
  box-sizing: border-box;
  }
  
.log-con-1{
  display: contents;
  align-items: center;
  text-align: center;
  padding: 16px;
}
```


### Js
The third layer gives the opportunity to provide users with enhanced usability.


```javascript
// will display the second fieldset
// Will also display the submit button
form.addEventListener('keydown', function() {
    textValidation();
    fieldsetOne();
    if (textvalidate == true && fieldvalidate == true) {
        fieldset[1].style.display = "block";
        submit.style.display = "block";
    } else {
    }
});
```



link: https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

### Sources
Dubey, P. (2018, November 7). What is Progressive Enhancement, and why it matters. Retrieved June 11, 2020, from https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
