## Week 1 - create react app

使用 CRA 創建 react app with ts, tailwind

1. 參考[步驟](https://www.linkedin.com/pulse/setup-reactjs-typescript-tailwind-css-koji-kanao/?trk=articles_directory)

2. 透過 [craco](https://github.com/gsoft-inc/craco) 覆蓋 create-react-app 配置而不需 effect

3. 依照文章中第四步設定 craco.config.js 會出現以下錯誤
```cmd
UnhandledPromiseRejectionWarning: TypeError: match.loader.options.plugins is not a function
```
[解決方法](https://stackoverflow.com/questions/70403417/typeerror-match-loader-options-plugins-is-not-a-function)


