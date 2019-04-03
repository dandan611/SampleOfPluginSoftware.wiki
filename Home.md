Welcome to the SampleOfPluginSoftware wiki!

## JIRAのプラグイン開発をするときのメモ

* 下記のサイトを参考にし、atlassian SDKを入れるとよい
  * https://developer.atlassian.com/server/framework/atlassian-sdk/set-up-the-atlassian-plugin-sdk-and-build-a-project/

* プラグインはJavaのOSGiフレームワークを利用している

### JIRA Softwareモジュールの挿入

* 作成したプラグインフォルダにある`pom.xml`に下記項目を追加する


```
[pom.xml]
                <configuration>
                    <productVersion>${jira.version}</productVersion>
                            (省略)
                    </instructions>

                    <applications>
                        <application>
                            <applicationKey>jira-software</applicationKey>
                            <version>${jira.software.version}</version>
                        </application>
                    </applications>

                </configuration>
```

```
[pom.xml]
    <properties>
        <jira.version>7.13.0</jira.version>
        <amps.version>8.0.0</amps.version>
        <jira.software.version>7.13.0</jira.software.version>
        <plugin.testrunner.version>2.0.1</plugin.testrunner.version>

```

### バージョン変更

* 作成したプラグインフォルダにある`pom.xml`に下記項目を変更したいバージョンに修正する
  * 利用できるバージョンは未調査

```
(調査中)
```

### 参照

* https://developer.atlassian.com/server/framework/atlassian-sdk/configure-amps-to-run-jira-core-with-additional-applications-installed/?_ga=2.230380444.1853859364.1554083378-1147696247.1547177275


以上。