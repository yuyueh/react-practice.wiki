## Week 1 - create react app

### CRA 創建 react app with ts, tailwind

1. 參考[步驟](https://www.linkedin.com/pulse/setup-reactjs-typescript-tailwind-css-koji-kanao/?trk=articles_directory)

2. 透過 [craco](https://github.com/gsoft-inc/craco) 覆蓋 create-react-app 配置而不需 eject

3. 依照文章中第四步設定 craco.config.js 會出現以下錯誤
```cmd
UnhandledPromiseRejectionWarning: TypeError: match.loader.options.plugins is not a function
```
[解決方法](https://stackoverflow.com/questions/70403417/typeerror-match-loader-options-plugins-is-not-a-function)

### CI/CD部屬版本

檔案參考 /.github/workflows/development.yml

1. CD 做 git push 需要權限，先建立私有 [token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

2. 再到 repo 設定環境變數，[這邊](https://github.com/yuyueh/react-practice/settings/secrets/actions)

3. development.yml 透過 ${{secrets.key_name}} 取值

## Week 2 - JSX, Rending element, Component

1. JSX 預設防範注入攻擊

2. Babel 將 JSX 編譯為呼叫 React.createElement()
```jsx
const element = (
  <h1 className="greeting">
    Hello, World!
  </h1>
);
```
```js
const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, World!'
);
```
最後 createElement 會回傳 VNode

3. React element 是 immutable 的。如果直接修改會噴錯

4. Component 分為 unction Component 與 Class Component

5. 當一個 element 為小寫字母開頭時，它就會指向內建的 component，例如 <div> 或 <span> 會生產成字串 'div' 或 'span' 並傳遞給 React.createElement。像 <Foo /> 大寫字母開頭的 element 會編譯成 React.createElement(Foo) 並且在你的 JavaScript 檔案裡對應自定義或導入的 component。

6. react 17 or 18 以上已不用特別 import react

7. React source code 
注意下圖768行，prop 會被 react 做 [Object.freeze](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)

![](https://i.imgur.com/FiRQQd5.jpg)

因此修改 prop 的值會報錯(但解構後不受影響)

![](https://i.imgur.com/NDhyrDD.jpg)
