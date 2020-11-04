[WSL2 TO GCP SERVER USED BY SSH](https://medium.com/google-cloud-apac/gcp-ssh-%EB%A1%9C-gce-vm-%EC%A0%91%EC%86%8D%EB%B0%A9%EB%B2%95-%EC%A2%80-%EB%8D%94-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0-cb37dce39f87) 

가장 먼저 VM 접근을 위해서 새로운 SSH 키를 만들어야 합니다.

https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys#createsshkeys

![Image for post](https://miro.medium.com/max/60/0*4L9jYEgefiE6aLUr?q=20)

![Image for post](https://miro.medium.com/max/858/0*4L9jYEgefiE6aLUr)

하단의 ssh-keygen 명령을 통해서 간단하게 SSH 키를 생성합니다. 일반적으로 SSH public key/private key 가 쌍으로 생성되며 참고로 ssh key 만들때 사용한 Username 이 실제 ssh 접속시에 사용됩니다.

```
ssh-keygen -t rsa -f ~/.ssh/keyfile01 -C jungwoon
```

![Image for post](https://miro.medium.com/max/60/0*OEBftXj_TZYmzLwh?q=20)

![Image for post](https://miro.medium.com/max/731/0*OEBftXj_TZYmzLwh)

자신만 비공개 키를 읽을 수 있도록 권한을 수정합니다.

```
chmod 400 ~/.ssh/keyfile01
```

다음으로 생성된 public key 를 확인 및 내용을 복사합니다.

~/.ssh/keyfile01.pub 파일 확인 및 복사

![Image for post](https://miro.medium.com/max/60/0*opGnWTVfvsugGeEq?q=20)

![Image for post](https://miro.medium.com/max/1089/0*opGnWTVfvsugGeEq)

GCP 관리콘솔에 접속해서 접근하려는 GCE 인스턴스에서 ‘수정’ 버튼을 클릭한 후 복사해둔 public key 인 keyfile01.pub 의 ssh 키를 입력합니다.

![Image for post](https://miro.medium.com/max/60/0*feE1jUl_T4VRaoyl?q=20)

![Image for post](https://miro.medium.com/max/669/0*feE1jUl_T4VRaoyl)

정상적으로 public key 가 복사되었으면 ‘저장’ 버튼을 클릭하여 설정을 저장합니다.

이제 실제로 SSH 접속을 시도해 보겠습니다. ssh 접속시에는 이전에 생성해둔 private key 가 필요합니다.(keyfile01) 하단과 같은 ssh 명령을 통해서 접속을 테스트 합니다.

++(GCP->메타데이터->SSH 키값 추가!)

```
ssh -i ~/.ssh/keyfile01 jungwoon@34.73.213.64
```

![Image for post](https://miro.medium.com/max/60/0*nwNgEftxYlV1cilQ?q=20)

![Image for post](https://miro.medium.com/max/701/0*nwNgEftxYlV1cilQ)

보시면 아시겠지만 자동으로 ssh 키만들때 사용한 사용자가 VM에 생성되며 해당 이름으로 접속 가능한 것을 확인 가능합니다.

ssh key 를 생성한 Cloud Shell 이 아니라 외부에서 접속하는 경우에는 Cloud shell 에서 생성해둔 private key 를 다운로드 해야 합니다.

![Image for post](https://miro.medium.com/max/60/0*-CebiLb_6tSPsvyU?q=20)

![Image for post](https://miro.medium.com/max/1600/0*-CebiLb_6tSPsvyU)

데스크탑에 다운로드 한 private key 는 사용과 보안을 위해서 권한을 하단과 같이 조정 합니다.

```
chmod 400 ./keyfile01
```

이제 gcloud 가 아닌 ssh 명령을 이용해서 접속 테스트를 해봅니다. 외부의 타사도구라도 정상적으로 접속이 가능한 것을 확인 가능합니다.

```
ssh -i ./keyfile01 jungwoon@34.73.213.64
ssh -i ./wsl2-key sumean@외부IP
```

![Image for post](https://miro.medium.com/max/60/0*7hQXeDmytPioPLtm?q=20)

![Image for post](https://miro.medium.com/max/610/0*7hQXeDmytPioPLtm)