You can place badges on your OpenBazaar page to identify your Terms & Conditions, as well as any [alternative modules](https://github.com/obmods/anubis/blob/master/modules.md).

To place a badge, navigate in the OpenBazaar client to Settings -> Page -> About, and paste this HTML at the top:

```html
<a href=""><img src=""></a>
```

Now find the badge you want on a webpage, like this one: <a href="https://github.com/obmods/anubis#"><img src="https://camo.githubusercontent.com/4b1f65a4a69f49982097aa0f9aede9793e132bf7/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f5465726d73253230253236253230436f6e646974696f6e732d416e756269732d626c75652e737667"></a>

Right click -> Copy Link (Address). Paste that link into the first set of double-quotes:

```html
<a href="https://github.com/obmods/anubis#"><img src=""></a>
```

Go back to the badge, and Right click -> Copy Image Address. Paste that link into the second set of double-quotes:

```html
<a href="https://github.com/obmods/anubis#"><img src="https://camo.githubusercontent.com/4b1f65a4a69f49982097aa0f9aede9793e132bf7/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f5465726d73253230253236253230436f6e646974696f6e732d416e756269732d626c75652e737667"></a>
```

That's it! If you want to add more badges for modules, put a space after `</a>`, and repeat the process. Then hit Save Changes.