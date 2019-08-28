1) Confirme com o Henrique (bradesco) e com o time de operação internet o início da RDM

2) Acessar a jump linux (IBMLNXPRJMP01) ssh 10.199.103.63

3) Acessar o ICP de PROD via cloudctl login -a https://10.199.109.186:8443 -n kube-system

4) Execute um kubectl delete ing bpcf-posicao-consolidada -n pfl2

5) Peça para o time de operação internet efetuar os deploys via UCD, iniciando pelo bcpf-posicao-consolidada e bcpf-investimento-app e depois os demais

6) Enquanto eles fazem os deploys, faça um ssh 10.199.103.11

7) Execute um docker images | egrep "(posicao-consolidada|investimento-app)" | egrep "(2.3.3|2.3.5)" | grep icpsvc

8) Faça um docker login icpprd1.icp:8500 (user admin)

9) Execute os docker tag:
    docker tag icpsvc.icp:8500/pfl2/bcpf-posicao-consolidada:2.3.3 icpprd1.icp:8500/pfl2/bcpf-posicao-consolidada:2.3.3
    docker tag icpsvc.icp:8500/pfl2/bcpf-investimeto-app:2.3.5 icpprd1.icp:8500/pfl2/bcpf-investimento-app:2.3.5

10) Execute os docker push:
    docker push icpprd1.icp:8500/pfl2/bcpf-posicao-consolidada:2.3.3
     docker push icpprd1.icp:8500/pfl2/bcpf-investimento-app:2.3.5

11) Exit e volte para a jump 10.199.103.63

12) Assim que os deploys via UCD do posicao-consolidada e do investimento-app acabarem, vá no /tmp da Jump 10.199.103.63

13) Verifique que deve existir uma pasta "canary". Acesse a mesma, e dentro haverá um script que acredito terá o nome de "canary_v2.sh". Abaixo segue a execução do mesmo:

./canary_v2.sh --log-level debug --create --namespace pfl2 --project bcpf-posicao-consolidada --version 2.2.22 --newversion 2.3.3 --icp icpprd1 --rule ~/rules.yaml

./canary_v2.sh --log-level debug --create --namespace pfl2 --project bcpf-investimento-app --version 2.2.66 --newversion 2.3.5 --icp icpprd1 --rule ~/rules.yaml

* CONFIRME A EXECUÇÃO E A LINHA COM O HUMBERTO DE GBS

14) Ao término, e sem problemas, deixe GBS testar.

