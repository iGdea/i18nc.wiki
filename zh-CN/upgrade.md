

## 新老参数转换


### 转换对应表

| 老配置   | 新配置 |
|--------------------------------------------------------|----------|
| `I18NHandler.style.proxyGlobalHandler.enable` = `true` | `I18NHandler.style.codeStyle` = `proxyGlobalHandler` |
| `isMinFuncTranslateCode` = `false`                     | `I18NHandler.style.minFuncCode` = `true`<br/>`I18NHandler.style.minFuncJSON` = `false` |
| `isMinFuncTranslateCode` = `true`                      | `I18NHandler.style.minFuncCode` = `true`<br/>`I18NHandler.style.minFuncJSON` = `true` |
| `isProxyGlobalHandler` = `true`                        | `I18NHandler.style.codeStyle` = `proxyGlobalHandler` |
| `minTranslateFuncCode` = `all`                         | `I18NHandler.style.minFuncCode` = `true`<br/>`I18NHandler.style.minFuncJSON` = `true` |
| `minTranslateFuncCode` = `none`                        | `I18NHandler.style.minFuncCode` = `false`<br/>`I18NHandler.style.minFuncJSON` = `false` |
| `minTranslateFuncCode` = `onlyFunc`                    | `I18NHandler.style.minFuncCode` = `true`<br/>`I18NHandler.style.minFuncJSON` = `false` |


#### 新旧改名对照表

|                                               老版本 | 新版本                                                   |
|----------------------------------------------------:|:--------------------------------------------------------|
|                                   assignLineStrings | events.assignLineStrings                                |
|                                          beforeScan | events.beforeScan                                       |
|                                    codeModifiedArea | codeModifyItems                                         |
|                        codeModifiedArea.I18NHandler | I18NHandler.upgrade.enable                              |
|                                             cutword | events.cutword                                          |
|                                          cutWordReg | cutwordReg                                              |
|                                      defaultFileKey | I18NHandler.data.defaultFileKey                         |
|                            defaultTranslateLanguage | I18NHandler.data.defaultLanguage                        |
|                                         handlerName | I18NHandlerName                                         |
| I18NHandler.style.proxyGlobalHandler.ignoreFuncCode | I18NHandler.style.proxyGlobalHandler.ignoreFuncCodeName |
|                         I18NHandler.upgrade.version | I18NHandler.upgrade.checkVersion                        |
|                        I18NhandlerTpl:GetGlobalCode | I18NHandler.tpl.getLanguageCode                         |
|                      I18NhandlerTpl:LanguageVarName | I18NHandler.tpl.languageVars.name                       |
|                        I18NhandlerTpl_GetGlobalCode | I18NHandler.tpl.getLanguageCode                         |
|                      I18NhandlerTpl_GetLanguageCode | I18NHandler.tpl.getLanguageCode                         |
|                      I18NHandlerTPL_GetLanguageCode | I18NHandler.tpl.getLanguageCode                         |
|                      I18NhandlerTpl_LanguageVarName | I18NHandler.tpl.languageVars.name                       |
|                         I18NhandlerTpl_LanguageVars | I18NHandler.tpl.languageVars                            |
|                         I18NHandlerTPL_LanguageVars | I18NHandler.tpl.languageVars                            |
|                        I18NHandlerTPL_NewFooterCode | I18NHandler.tpl.newFooterCode                           |
|                        I18NhandlerTpl_NewFooterCode | I18NHandler.tpl.newFooterCode                           |
|                        I18NHandlerTPL_NewHeaderCode | I18NHandler.tpl.newHeaderCode                           |
|                        I18NhandlerTpl_NewHeaderCode | I18NHandler.tpl.newHeaderCode                           |
|                     isCheckClosureForNewI18NHandler | I18NHandler.insert.checkClosure                         |
|                           isClosureWhenInsertedHead | I18NHandler.insert.checkClosure                         |
|                  isIgnoreCodeProxyGlobalHandlerName | I18NHandler.style.proxyGlobalHandler.ignoreFuncCodeName |
|                   isIgnoreI18NHandlerTranslateWords | I18NHandler.data.ignoreFuncWords                        |
|                           isInjectAllTranslateWords | I18NHandler.style.comment4nowords                       |
|                              isInsertToDefineHalder | I18NHandler.insert.priorityDefineHalder                 |
|                                     isPartialUpdate | I18NHandler.upgrade.partial                             |
|                                   loadTranslateJSON | events.loadTranslateJSON                                |
|                                    newTranslateJSON | events.newTranslateJSON                                 |
|                                   pickFileLanguages | I18NHandler.data.onlyTheseLanguages                     |
|                              proxyGlobalHandlerName | I18NHandler.style.proxyGlobalHandler.name               |

**注意**

`I18NhandlerTpl_GetGlobalCode` `I18NhandlerTpl:GetGlobalCode` 转换的时候，
需要使用函数继续包裹（将`$GetLanguageCode`替换成原来的值）

```javascript
// 最新代码见 https://github.com/Bacra/node-i18nc-core/blob/master/lib/upgrade/tpl/depd_getlanguagecode_handler.js

function GetLanguageCodeHandler(cache)
{
	var g = cache.g || (cache.g = $GetLanguageCode);
	return g.$LanguageVars.name$;
}
```
