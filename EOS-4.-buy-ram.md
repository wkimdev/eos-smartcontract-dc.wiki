## RAM 구입/판매  
- 기본명령어 : `$ cleos -u <BP주소:포트> system buyram <내 account> <내 account> '1.0000 EOS'`
- 이런것도 있음.. 참고 : `$ cleos -u <BP주소:포트> system undelegatebw <내 account> <내 account> '200.0000 EOS' '100.0000 EOS'` ---> '200 EOS' 는 Net Bandwidth, '100 EOS'는 CPU bandwidth
- 실제 사용 명령어 : `./cleos.sh system buyram doublechainw doublechainw '0.001 EOS'`

- 제대로 buy된 경우 아래와 같이 뜬다.

```
#         eosio <= eosio::buyram                {"payer":"doublechainw","receiver":"doublechainw","quant":"0.0010 EOS"}
#   eosio.token <= eosio.token::transfer        {"from":"doublechainw","to":"eosio.ram","quantity":"0.0009 EOS","memo":"buy ram"}
#  doublechainw <= eosio.token::transfer        {"from":"doublechainw","to":"eosio.ram","quantity":"0.0009 EOS","memo":"buy ram"}
#     eosio.ram <= eosio.token::transfer        {"from":"doublechainw","to":"eosio.ram","quantity":"0.0009 EOS","memo":"buy ram"}
#   eosio.token <= eosio.token::transfer        {"from":"doublechainw","to":"eosio.ramfee","quantity":"0.0001 EOS","memo":"ram fee"}
#  doublechainw <= eosio.token::transfer        {"from":"doublechainw","to":"eosio.ramfee","quantity":"0.0001 EOS","memo":"ram fee"}
#  eosio.ramfee <= eosio.token::transfer        {"from":"doublechainw","to":"eosio.ramfee","quantity":"0.0001 EOS","memo":"ram fee"}

```