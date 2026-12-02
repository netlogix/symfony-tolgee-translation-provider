# [2.3.0](https://github.com/netlogix/symfony-tolgee-translation-provider/compare/v2.2.0...v2.3.0) (2026-12-02)


### Bug Fixes

* only treat no_exported_result as empty export ([0f5fe65](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/0f5fe656c27867b03c30ac6cdc36e04e55b65c41))


### Features

* adds message_format DSN option for exports ([d149d10](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/d149d10cb3c7435a5e4a563e5f34558ec2bc757f))

# [2.2.0](https://github.com/netlogix/symfony-tolgee-translation-provider/compare/v2.1.0...v2.2.0) (2026-11-27)


### Features

* adds in-context translation core ([b82142b](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/b82142b48cee0be860a4cbc5b42b0d152ca0b520))
* replaces Symfony 8.0 with 7.4 in the test matrix ([c29c0fe](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/c29c0fe39cd6d66575351aef4368c6f79d244101))

# [2.1.0](https://github.com/netlogix/symfony-tolgee-translation-provider/compare/v2.0.0...v2.1.0) (2026-10-23)


### Bug Fixes

* avoid PHP 8.0+ only syntax in code the PHP 7.4 matrix rows run ([b8acc53](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/b8acc53e8e93f79f450d35ae800866af68c51ec5))
* commit mago lock file and drop EOL Symfony 7.0 from CI matrix ([2d71e50](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/2d71e50bced97e4eab81ca4f163df0d5b1d73160))
* declare ext-zip extension requirement ([e83c49f](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/e83c49f5bc17b85c2fe777a47e45414ff320fa55))
* fixed authentication in release sync workflow ([502d82f](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/502d82facf6a02583db6d11af7a624f573ea8371))
* isolate mago into a vendor-bin namespace so PHP 7.4/8.0 installs work ([15a3883](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/15a3883f100bc9e7bb3dc8a8e0042f2d87d3aab7))


### Features

* add Symfony 8 support ([4b7bb80](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/4b7bb803c6f08080860c3462b538527d2b0c984f))
* added .idea to gitignore ([bc517da](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/bc517dad3a15376610c880f50cdbb83f5f2a251b))
* added composer version guard workflow ([f6e0786](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/f6e0786b4d44850c86cfbe7216a1f426d7b59b59))
* added github release workflow ([7f0aff0](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/7f0aff098dd923213144b4d9ef03a43c79c9b1b3))
* added node_modules to gitignore ([0eb938e](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/0eb938e188929ac399089f7228a12098af8a8d0e))
* added version info to composer ([cdaafbc](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/cdaafbcbf3e2e1addea1650a39c3fb6f16edd065))
* Enhance Dependabot configuration for GitHub Actions and Composer ([dac5ae3](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/dac5ae309d0e4ae7ca3ff7ff630b0aaa234147e1))
* reads untranslated keys as empty strings ([b2f958c](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/b2f958cfaff98d64fd79cc5dbb2ea87c0c7c2abf))
* updates release workflow to work with netlogix release bot ([343afda](https://github.com/netlogix/symfony-tolgee-translation-provider/commit/343afda76edf88161815617f23dbb78219121662))
