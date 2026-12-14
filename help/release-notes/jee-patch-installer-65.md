---
title: AEM Forms JEE 补丁安装程序
description: 了解如何使用 AEM Forms JEE 补丁安装程序修复 AEM 6.5 Forms 组件中的问题。
content-type: reference
exl-id: 6b17472b-9226-4319-b305-4dba862d21af
hide: true
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 095cb8e03dc9de007ce81380c8688150d4ec94cb
workflow-type: tm+mt
source-wordcount: '594'
ht-degree: 69%
---
# AEM Forms JEE 补丁安装程序 {#aem-forms-jee-patch-installer}

>[!NOTE]
>
>如需了解更多信息或获取补丁，请[联系支持人员](https://experienceleague.adobe.com/zh-hans?support-solution=General&support-tab=home#support)。

## 关于补丁安装程序 {#about-the-patch-installer}

AEM 6.5 Forms JEE 补丁安装程序包含此补丁发布之前 AEM 6.5 Forms JEE 所有组件的所有已修复问题。 请参阅最新的[服务包发行说明](release-notes.md)，获取已修复问题的完整列表。

## 安装补丁的先决条件 {#prerequisites-to-installing-the-patch}

* AEM 6.5 Forms

## 安装和配置修补程序 {#installing-and-configuring-the-patch}

1. 请先备份 &lt;*AEM_forms_root*>/deploy 文件夹。 如果您决定卸载快速修补程序，则必须执行此操作。
1. 停止应用程序服务器。
1. 将补丁安装程序存档文件提取到硬盘。
1. 在根据您所使用的操作系统命名的目录中：

   * **窗口**
     导航到安装介质上的相应目录或硬盘上复制安装程序的文件夹，然后双击aemforms65_cfp_install.exe文件。

     * （Windows 32 位）`Windows\Disk1\InstData\VM`
     * （Windows 64 位）`Windows_64Bit`\ `Disk1\InstData\VM`

   * **Linux®**
     导航到相应的目录，然后在命令提示符下键入`./aem65_cfp_install.bin`。

     * （Linux®）`Linux/Disk1/InstData/NoVM`

   这会启动安装向导，引导您完成安装。

1. 在“Introduction”面板上，单击 **[!UICONTROL Next]**。
1. 在&#x200B;**选择安装文件夹**&#x200B;屏幕上，验证显示的默认位置对于您的现有安装是否正确，或者单击&#x200B;**[!UICONTROL 浏览]**&#x200B;以选择安装AEM Forms的替代文件夹，然后单击&#x200B;**[!UICONTROL 下一步]**。
1. 阅读“Quick Fix Patch Summary”信息，然后单击 **[!UICONTROL Next]**。
1. 阅读“Pre-Installation Summary”信息，然后单击 **[!UICONTROL Install]**。
1. 安装完成后，单击 **[!UICONTROL Next]** 以将快速修补程序更新应用到已安装的文件。

1. **[仅适用于 Windows]：**&#x200B;请执行以下操作：
   * 在单击&#x200B;**[!UICONTROL 完成]**&#x200B;之前，取消选择&#x200B;**启动配置管理器**&#x200B;选项。 使用 `[aem-forms root]\configurationManager\bin` 中的 **ConfigurationManager.bat** 文件运行&#x200B;**配置管理器**。

   * 或者在单击&#x200B;**[!UICONTROL 完成]**&#x200B;之前，取消选择&#x200B;**启动配置管理器**&#x200B;选项。 如果要通过 **ConfigurationManager.exe** 或 **ConfigurationManager_IPv6.exe** 运行&#x200B;**配置管理器**，请先进入 *`<AEMForms_Install_Dir>\configurationManager\bin`* 目录，将 **ConfigurationManager.lax** 和 **ConfigurationManager_IPV6.lax** 替换为最新的 [ConfigurationManager.lax](/help/assets/ConfigurationManager.lax) 和 [ConfigurationManager_IPV6.lax](/help/assets/ConfigurationManager_IPv6.lax) 文件，然后在这两个文件中查找并将 **axis-1.4.1.1.jar** 替换为 **axis-1.4.1.2.jar**。

   >[!NOTE]
   >
   >通过使用 **ConfigurationManager.bat** 文件，可以避免手动更新 .lax 文件名称。
   >

1. **[仅适用于基于 Unix 的系统]：**

   * 默认情况下，系统会选中&#x200B;**启动配置管理器**&#x200B;复选框。 单击&#x200B;**[!UICONTROL 完成]**&#x200B;可立即运行配置管理器，或者如果希望稍后再运行&#x200B;**配置管理器**，请在单击&#x200B;**[!UICONTROL 完成]**&#x200B;之前取消选中&#x200B;**启动配置管理器**&#x200B;选项。 您也可以稍后通过运行 `[AEM_forms_root]/configurationManager/bin` 目录下的相应脚本来启动&#x200B;**配置管理器**。

1. 根据您的应用程序服务器，选择以下文档之一，然后按照&#x200B;*配置和部署AEM Forms*&#x200B;部分中的说明操作。

   * [安装和部署AEM forms for JBoss®](https://www.adobe.com/go/learn_aemforms_installJBoss_65_cn)
   * [安装和部署AEM forms for WebSphere®](https://www.adobe.com/go/learn_aemforms_installWebSphere_65_cn)

1. （仅适用于 JBoss®）在安装补丁并配置服务器后，请删除 JBoss® 应用程序服务器下的 tmp 和 work 目录。

## 部署后的配置 {#post-deployment-configurations}

### SAML 配置 {#saml-configurations}

如果配置了SAML身份验证并且遇到大型IDP元数据问题，请在安装修补程序后执行以下操作：

1. 在应用程序服务器中设置以下系统属性：\
   `um.saml.enable.large.xml=true`
1. 重新启动服务器。
1. 删除现有的 SAML 身份验证提供程序，并根据 SAML 设置为现有域重新添加这些身份验证提供程序。

>[!NOTE]
>
> 建议使用“Ctrl + C”键盘快捷键停止SDK。 使用替代方法重新启动AEM SDK，例如，停止Java进程，会导致AEM开发环境不一致。

## 受影响的模块 {#impacted-modules}

* 文档服务
* 文档安全
* 基础 JEE

[联系支持人员](https://experienceleague.adobe.com/zh-hans?support-solution=General&support-tab=home#support)
