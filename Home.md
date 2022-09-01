### How does this work?
This is a basic proxy script that you can use for your server. It was written in [TypeScript](https://www.typescriptlang.org/) and uses [node.js](https://nodejs.org) as runtime. It was originally written by [@flamexdev](https://github.com/flamexdev/proxy), but I, [@Luna-devv](https://github.com/Luna-devv), am maintaining this heavily modified fork to provide a stable and feature rich script for the community.

### For what I need this?
So what's a Proxy you might ask? <br />
If you have your own server, like a VPS ([`Get a VPS`](https://lunish.nl/ref)) and you want to host a website on it, you can by default access it using your server's IP (let's use `123.456.789` here) and the port on which your website is running (let's use `3000` here).

That means you can go on your website using `123.456.789:3000`, but that won't look good, is hard to remember and insecure. So you can put this into a domain you bought ([`Buy a Domain`](https://porkbun.com)) (let's use `example.com` here), but the issue here would be, the only way getting access to the website with `example.com`, would be by launching the website on port `80`.

This might be fine if you only have 1 website, but it will get hard if you have 2 or more websites since there is no way 2 things are using the same port. So this is where this [proxy script](https://github.com/Luna-devv/proxy) comes in. You can launch this script on port `80`, and launch all your websites on different ports, and they will still be able to connect to a domain :^)