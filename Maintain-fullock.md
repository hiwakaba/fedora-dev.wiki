$ fedpkg --user=hiwkby clone ${PKG_NAME}; cd ${PKG_NAME}
$ vi ${PKG_NAME}.spec
$ export NEW_VERSION=1.0.57
$ wget [https://github.com/yahoojapan/fullock/archive/v${NEW_VERSION}/fullock-${NEW_VERSION}.tar.gz](https://github.com/yahoojapan/fullock/archive/v$%7BNEW_VERSION%7D/fullock-$%7BNEW_VERSION%7D.tar.gz)

2. モック環境でビルド
$ fedpkg mockbuild --enablerepo=local

3. Kojiでビルド
$ kinit -n @FEDORAPROJECT.ORG -c FILE:armor.ccache
$ export KRB5CCNAME=/tmp/ticket
$ kinit -T FILE:armor.ccache hiwkby@FEDORAPROJECT.ORG
$ koji build --scratch rawhide *.src.rpm

4. ソースコードをコミット
$ fedpkg new-sources fullock-${NEW_VERSION}.tar.gz
$ fedpkg diff
$ fedpkg commit
$ fedpkg push

5. 公式パッケージビルド
Do an 'official' build of the latest pushed changes
$ fedpkg build
$ fedpkg update