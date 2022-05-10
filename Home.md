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
