

## 废弃特性说明


### Options 参数调整

#### minTranslateFuncCode

设置为 `all`，对应新配置

 * `I18NHandler.style.minFuncCode` = `true`
 * `I18NHandler.style.minFuncJSON` = `true`

设置为 `onlyFunc`，对应新配置

 * `I18NHandler.style.minFuncCode` = `true`
 * `I18NHandler.style.minFuncJSON` = `false`

设置为 `none`，对应新配置

 * `I18NHandler.style.minFuncCode` = `false`
 * `I18NHandler.style.minFuncJSON` = `false`


#### isMinFuncTranslateCode

设置为 `true`，对应新配置

 * `I18NHandler.style.minFuncCode` = `true`
 * `I18NHandler.style.minFuncJSON` = `true`

设置为 `false`，对应新配置

 * `I18NHandler.style.minFuncCode` = `false`
 * `I18NHandler.style.minFuncJSON` = `true`


#### 参数名修改对应表

| 老版本                              | 新版本                                               |
|-----------------------------------:|-----------------------------------------------------|
|                         cutWordReg | cutwordReg                                          |
|                        handlerName | I18NHandlerName                                     |
|                     defaultFileKey | I18NHandler.data.defaultFileKey                     |
|           defaultTranslateLanguage | I18NHandler.data.defaultLanguage                    |
|                  pickFileLanguages | I18NHandler.data.onlyTheseLanguages                 |
|  isIgnoreI18NHandlerTranslateWords | I18NHandler.data.ignoreFuncWords                    |
|                    isPartialUpdate | I18NHandler.upgrade.partial                         |
|          isInjectAllTranslateWords | I18NHandler.style.comment4nowords                   |
|               isProxyGlobalHandler | I18NHandler.style.proxyGlobalHandler.enable         |
|             proxyGlobalHandlerName | I18NHandler.style.proxyGlobalHandler.name           |
| isIgnoreCodeProxyGlobalHandlerName | I18NHandler.style.proxyGlobalHandler.ignoreFuncCode |
|    isCheckClosureForNewI18NHandler | I18NHandler.insert.checkClosure                     |
|          isClosureWhenInsertedHead | I18NHandler.insert.checkClosure                     |
|             isInsertToDefineHalder | I18NHandler.insert.priorityDefineHalder             |
|     I18NHandlerTPL_GetLanguageCode | I18NHandler.tpl.getLanguageCode                     |
|        I18NHandlerTPL_LanguageVars | I18NHandler.tpl.languageVars                        |
|       I18NHandlerTPL_NewHeaderCode | I18NHandler.tpl.newHeaderCode                       |
|       I18NHandlerTPL_NewFooterCode | I18NHandler.tpl.newFooterCode                       |
|     I18NhandlerTpl_GetLanguageCode | I18NHandler.tpl.getLanguageCode                     |
|        I18NhandlerTpl_LanguageVars | I18NHandler.tpl.languageVars                        |
|       I18NhandlerTpl_NewHeaderCode | I18NHandler.tpl.newHeaderCode                       |
|       I18NhandlerTpl_NewFooterCode | I18NHandler.tpl.newFooterCode                       |
|     I18NhandlerTpl_LanguageVarName | I18NHandler.tpl.languageVars.name                   |
|     I18NhandlerTpl:LanguageVarName | I18NHandler.tpl.languageVars.name                   |
|       I18NhandlerTpl_GetGlobalCode | I18NHandler.tpl.getLanguageCode                     |
|       I18NhandlerTpl:GetGlobalCode | I18NHandler.tpl.getLanguageCode                     |
|                   codeModifiedArea | codeModifyItems                                     |
|       codeModifiedArea.I18NHandler | I18NHandler.upgrade.enable                          |
|        I18NHandler.upgrade.version | I18NHandler.upgrade.checkVersion                    |
|                  loadTranslateJSON | events.loadTranslateJSON                            |
|                   newTranslateJSON | events.newTranslateJSON                             |
|                         beforeScan | events.beforeScan                                   |
|                            cutword | events.cutword                                      |
|                  assignLineStrings | events.assignLineStrings                            |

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
