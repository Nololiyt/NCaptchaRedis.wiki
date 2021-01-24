Welcome to the NCaptchaRedis wiki!

***

This is an extension library of [`NCaptcha`](//github.com/Nololiyt/NCaptcha/wiki).

The library uses redis to implement these two interfaces:
* `ITicketFactory`.
* `ICaptchaAnswerSaver<string>` in [`NCaptcha.CaptchaFactories.Base`](./NCaptcha.CaptchaFactories.Base).