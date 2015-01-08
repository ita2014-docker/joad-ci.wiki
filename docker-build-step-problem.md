docker-build-stepプラグインを使ってdocker buildを行う際に、ONBUILD COPYが正常に動作していないようでした。

この辺りが関係あるかも: https://github.com/vjuranek/docker-build-step-plugin/issues/4

とりあえず、docker-build-stepプラグインをやめて、通常のCLIクライアントを使用するようにしました。（[該当コミット](https://github.com/ita2014-docker/joad-ci/commit/341051dbd5efdc2dd7c3c88a3a26da0ce0a79a81)）