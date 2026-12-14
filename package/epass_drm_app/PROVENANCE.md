# epass_drm_app 550f657 来源

这个 SDK 里的 `epass_drm_app` **不是**当前 GitHub `rhodesepass/drm_app_neo` 上游版本。

本地源码 cache 的记录：

```text
commit  550f657156a863ddcf16b1e6cc7e3285ff1eb91f
short   550f657
author  dev <dev@local>
date    2026-09-01 11:47:26 +0800
subject usbselect: add USB display button (choice 5)
branch  master（本地，无 remote）
```

因此旧写法：

```make
EPASS_DRM_APP_SITE = $(call github,rhodesepass,drm_app_neo,550f657)
```

会去请求 `rhodesepass/drm_app_neo` 的 550f657 归档；上游没有这个 commit，GitHub 和
`sources.buildroot.net` 都是 404，别人 clone 后无法构建。

现在源码随包携带：

```text
package/epass_drm_app/epass_drm_app-550f657.tar.gz
sha256 000b57f89c34c9ea2a3b05337856a0fbc9602a3c32cb5ab86c2cf37ef34f57af
```

`epass_drm_app.mk` 使用 `SITE_METHOD = file` 指向本目录，不再访问 GitHub。
