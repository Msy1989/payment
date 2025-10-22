# Payment

> 基于 .NET Core / ASP.NET Core 的跨平台支付 SDK 集合，帮助你在支付宝与微信支付之间快速、安全地构建统一的支付能力。

[![Build status](https://dev.azure.com/essensoft/payment/_apis/build/status/payment-Dev-CI)](https://dev.azure.com/essensoft/payment/_build/latest?definitionId=18)

## 目录

- [项目简介](#项目简介)
- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [解决方案结构](#解决方案结构)
- [安装与引用](#安装与引用)
- [配置指南](#配置指南)
- [使用示例](#使用示例)
- [开发指南](#开发指南)
- [依赖项说明](#依赖项说明)
- [常见问题](#常见问题)
- [社区支持](#社区支持)
- [捐赠](#捐赠)
- [开源协议](#开源协议)
- [致谢](#致谢)
- [JetBrains](#jetbrains)

## 项目简介

Payment 由 Essensoft 维护，提供一套面向支付宝与微信支付的跨平台 SDK。项目通过统一的配置模型、HttpClientFactory 驱动的客户端以及丰富的领域模型，覆盖了多种支付、退款、对账、证书管理和异步通知场景，适用于自建商户系统、服务商、多商户 SaaS 平台等业务。

项目支持多种商户接入方式：既可以使用支付宝普通公钥或公钥证书模式，也支持微信支付 V2 与 V3 接口、服务商/直连模式，帮助开发者以最少的样板代码完成主流支付能力接入。

## 功能特性

- **支付宝 SDK**：与官方 `alipay-sdk-net-all` 同步更新，覆盖扫码、App、Web、JSAPI、资金类操作、生活号等常用 API，兼容普通公钥与公钥证书两种签名体系。
- **微信支付 SDK**：同时支持 V2 与 V3 API，涵盖付款码、Native、JSAPI、小程序、App、H5、企业付款、服务商等业务能力，并提供平台/商户证书生命周期管理。
- **统一的依赖注入体验**：基于 ASP.NET Core 的 `IServiceCollection` 扩展封装，开箱即用的 `IAlipayClient`、`IWeChatPayClient` 及通知处理客户端。
- **强类型领域模型**：大量请求/响应/通知模型，避免手写字典或手动解析 JSON/XML，提高开发效率与可维护性。
- **完善的通知处理**：内置签名校验与消息解析工具，简化异步通知、回调、消息服务的验证流程。
- **独立的安全模块**：`Essensoft.AspNetCore.Payment.Security` 封装 AES、RSA、HMAC 等算法，为签名与加解密提供统一实现。
- **示例应用与测试**：提供 ASP.NET Core MVC 示例项目演示端到端支付流程，并包含关键流程的单元测试用例。

## 技术栈

- .NET Core 3.1 / ASP.NET Core 3.1
- 多目标框架：`netstandard2.1`、`netcoreapp3.1`
- `Microsoft.Extensions.Http` + `HttpClientFactory`
- `Microsoft.Extensions.Options` 用于配置绑定
- `System.Text.Json` 进行序列化/反序列化
- `System.Security.Cryptography` 提供 RSA/AES/HMAC 加解密
- xUnit 单元测试框架

## 解决方案结构

```
payment.sln
├─ src/
│  ├─ Essensoft.AspNetCore.Payment.Alipay/      # 支付宝 SDK、客户端、请求响应模型、通知解析
│  ├─ Essensoft.AspNetCore.Payment.WeChatPay/   # 微信支付 V2/V3 SDK、证书管理、通知解析
│  └─ Essensoft.AspNetCore.Payment.Security/    # AES、RSA、HMAC 等通用加解密工具库
├─ samples/
│  └─ WebApplicationSample/                    # ASP.NET Core MVC 示例，演示典型支付场景
└─ tests/
   └─ Essensoft.AspNetCore.Payment.Alipay.Tests/ # 关键流程的单元测试
```

- 解决方案入口为 `payment.sln`，可在 Visual Studio 2019 (16.6+) 或 VS Code 中打开。
- 示例项目覆盖二维码支付、手机网页、App 等典型流程，可直接运行体验端到端场景。

## 安装与引用

### 环境要求

- .NET Core SDK 3.1（仓库内的 `global.json` 固定为 3.1.403）
- Windows、macOS 或 Linux 任一平台
- 推荐 IDE：Visual Studio 2019 16.6+ 或 Visual Studio Code

### NuGet 包

Package  | NuGet | Downloads
-------- | :---- | :-------- 
Essensoft.AspNetCore.Payment.Alipay | [![NuGet](https://img.shields.io/nuget/v/Essensoft.AspNetCore.Payment.Alipay?style=flat-square)](https://www.nuget.org/packages/Essensoft.AspNetCore.Payment.Alipay) | [![Downloads](https://img.shields.io/nuget/dt/Essensoft.AspNetCore.Payment.Alipay?style=flat-square)](https://www.nuget.org/packages/Essensoft.AspNetCore.Payment.Alipay)
Essensoft.AspNetCore.Payment.WeChatPay | [![NuGet](https://img.shields.io/nuget/v/Essensoft.AspNetCore.Payment.WeChatPay?style=flat-square)](https://www.nuget.org/packages/Essensoft.AspNetCore.Payment.WeChatPay) | [![Downloads](https://img.shields.io/nuget/dt/Essensoft.AspNetCore.Payment.WeChatPay?style=flat-square)](https://www.nuget.org/packages/Essensoft.AspNetCore.Payment.WeChatPay)
Essensoft.AspNetCore.Payment.Security | [![NuGet](https://img.shields.io/nuget/v/Essensoft.AspNetCore.Payment.Security?style=flat-square)](https://www.nuget.org/packages/Essensoft.AspNetCore.Payment.Security) | [![Downloads](https://img.shields.io/nuget/dt/Essensoft.AspNetCore.Payment.Security?style=flat-square)](https://www.nuget.org/packages/Essensoft.AspNetCore.Payment.Security)

### 引用命令示例

```bash
# 支付宝 SDK
dotnet add package Essensoft.AspNetCore.Payment.Alipay

# 微信支付 SDK
dotnet add package Essensoft.AspNetCore.Payment.WeChatPay

#（可选）通用安全工具
dotnet add package Essensoft.AspNetCore.Payment.Security
```

## 配置指南

1. **注册服务与配置选项**（在 `Startup.ConfigureServices` 或 `Program.cs` 中）：

   ```csharp
   public void ConfigureServices(IServiceCollection services)
   {
       services.AddAlipay();
       services.AddWeChatPay();

       services.Configure<AlipayOptions>(Configuration.GetSection("Alipay"));
       services.Configure<WeChatPayOptions>(Configuration.GetSection("WeChatPay"));

       services.AddControllersWithViews();
   }
   ```

2. **在配置文件中填写商户信息**（节选自示例项目 `appsettings.json`）：

   ```json
   {
     "Alipay": {
       "AppId": "your-app-id",
       "AppPrivateKey": "your-app-private-key",
       "ServerUrl": "https://openapi.alipay.com/gateway.do",
       "SignType": "RSA2",
       "AppCert": "path-or-base64-of-app-cert",
       "AlipayPublicCert": "path-or-base64-of-alipay-public-cert",
       "AlipayRootCert": "path-or-base64-of-root-cert"
     },
     "WeChatPay": {
       "AppId": "your-app-id",
       "MchId": "your-mch-id",
       "Key": "api-key",
       "V3Key": "api-v3-key",
       "Certificate": "path-or-base64-of-p12",
       "RsaPublicKey": "optional-rsa-public-key"
     }
   }
   ```

   > 支付宝可选择“普通公钥”或“公钥证书”方式；微信支付 V3 接口需要配置商户证书与 APIv3 密钥。

3. **（可选）多商户场景**：可结合 `IOptionsMonitor<T>` 或 `IOptionsSnapshot<T>` 自定义管理不同商户的配置绑定，实现多商户动态切换。

更多详细说明请参考 `AlipayOptions`、`WeChatPayOptions` 类的注释。

## 使用示例

以下示例展示了在控制器中使用支付宝客户端发起 API 调用，并处理异步通知：

```csharp
public class PaymentController : Controller
{
    private readonly IAlipayClient _alipayClient;
    private readonly IOptions<AlipayOptions> _alipayOptions;
    private readonly IAlipayNotifyClient _alipayNotifyClient;

    public PaymentController(
        IAlipayClient alipayClient,
        IAlipayNotifyClient alipayNotifyClient,
        IOptions<AlipayOptions> alipayOptions)
    {
        _alipayClient = alipayClient;
        _alipayNotifyClient = alipayNotifyClient;
        _alipayOptions = alipayOptions;
    }

    public async Task<IActionResult> CreateOrder()
    {
        var model = new AlipayTradePrecreateModel
        {
            OutTradeNo = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds().ToString(),
            Subject = "Demo Order",
            TotalAmount = "0.01"
        };

        var request = new AlipayTradePrecreateRequest();
        request.SetBizModel(model);
        request.SetNotifyUrl("https://your.domain/alipay/notify");

        var response = await _alipayClient.CertificateExecuteAsync(request, _alipayOptions.Value);
        ViewBag.QrCode = response.QrCode;
        return View();
    }

    [HttpPost]
    public async Task<IActionResult> Notify()
    {
        var notify = await _alipayNotifyClient.CertificateVerifyNotifyAsync<AlipayTradeSuccessNotify>(Request, _alipayOptions.Value);
        // TODO: 根据 notify 中的信息执行业务逻辑
        return Content("success");
    }
}
```

微信支付 V2/V3 使用方式与上述类似，可分别注入 `Essensoft.AspNetCore.Payment.WeChatPay.V2.IWeChatPayClient` 或 `V3.IWeChatPayClient`，并结合相应的通知客户端进行签名验证。

更多完整示例请参考 `samples/WebApplicationSample` 目录，可通过以下命令运行：

```bash
dotnet run --project samples/WebApplicationSample/WebApplicationSample.csproj
```

## 开发指南

1. 克隆仓库并恢复依赖：

   ```bash
   git clone https://github.com/essensoft/payment.git
   cd payment
   dotnet restore payment.sln
   ```

2. 构建与测试：

   ```bash
   dotnet build payment.sln
   dotnet test payment.sln
   ```

3. 运行示例应用：

   ```bash
   dotnet run --project samples/WebApplicationSample/WebApplicationSample.csproj
   ```

4. 代码风格：仓库提供 `.editorconfig`，请在提交前保持文件格式与约定一致。

5. 贡献建议：在提交 PR 前，请确保新增/修改的支付场景附带相应单元测试或示例说明，并遵循现有的命名与目录结构。

## 依赖项说明

- **平台与框架**：基于 .NET Core 3.1 / ASP.NET Core 3.1，库项目额外兼容 `netstandard2.1`，可在 .NET 5+ 应用中引用。
- **核心依赖**：`Microsoft.Extensions.Http`、`Microsoft.Extensions.Options`、`System.Text.Json`、`System.Security.Cryptography` 等官方组件。
- **安全模块**：自研的 `Essensoft.AspNetCore.Payment.Security` 实现 AES、RSA、HMAC、签名工具，被支付宝/微信模块复用。
- **测试依赖**：使用 xUnit 进行单元测试，可根据需要扩展更多测试覆盖。

## 常见问题

- [常见问题及解决方法](https://github.com/essensoft/payment/issues/86)

## 社区支持

- Payment 交流①群: [522457525](https://shang.qq.com/wpa/qunwpa?idkey=aac56c8f02f54893267d3ac90787c1794a7687f3c31a923812a36b67c4ee6271)
- Payment 交流②群: [204076462](https://shang.qq.com/wpa/qunwpa?idkey=a77c990f2a8fca61f7eaf87ad34eae1a4ac4ebb98968a2602514dfba0c23c108)
- Payment 交流③群: [755039581](https://shang.qq.com/wpa/qunwpa?idkey=ef1dcf99efe9fe2cbb596ec743daa748f9296c1206bd19c64090ffe35a5e0ff9)

![QrCode](img/payment-qrcode.png)

- 项目地址： [GitHub](https://github.com/essensoft/payment) · [Gitee](https://gitee.com/essensoft/payment)

## 捐赠

感谢所有支持项目发展的朋友！[捐赠名单](FUNDING.md)

## 开源协议

本项目采用 [MIT](LICENSE) 协议开源。

## 致谢

- [Varorbc](https://github.com/Varorbc)
- [Alipay](https://github.com/alipay)

## JetBrains

[![JetBrains](img/jetbrains.png)](https://www.jetbrains.com/?from=payment)
