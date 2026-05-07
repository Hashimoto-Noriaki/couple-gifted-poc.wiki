## spec/factories/ 
***テストデータの設計図***です。***FactoryBot***が使います。                         
  
```rb
  # spec/factories/spots.rb                                                 
  factory :spot do         
    name { "テストスポット1" }                                              
    address { "東京都渋谷区" }
  end
```                                                                     
***テスト内で create(:spot) と書くだけでDBにデータを作れます***。               
                                                                        
## spec/models/             
***モデルのテストファイル***です。***バリデーション・アソシエーションが正しく動くかを検証***します。 
                                                           
```rb
  # spec/models/spot_spec.rb                                                
  it { should validate_presence_of(:name) }                                 
  it { should have_many(:spot_reviews) }
```
                                                                            
  ---                      
  関係をまとめると：                                                        
                           
  ```spec/factories/spots.rb```  →  ```テストデータの作り方を定義```
  ```spec/models/spot_spec.rb``` →  ```そのデータを使ってモデルをテスト```

## FactoryBotとは？                                                                            
⏺ ***テスト用のデータを簡単に作るためのgem***です。                               
                           
  FactoryBot がない場合：
```rb                                                  
  user = User.create!(
    email: "test@example.com",                                              
    password: "password123",  
    nickname: "テスト",     
    gender: "male",    
    relationship_status: "dating"                                           
  )
```                            
  毎回全カラムを書く必要があります。                                        
                           
  FactoryBot がある場合：
```rb                                                   
  user = create(:user)
```
1行で済みます。 ファクトリーに「デフォルト値」を定義しておくことで、テストで必要な部分だけ上書きできます。                                                          
```rb                                                                        
  create(:user, email: "custom@example.com")  # emailだけ変える 
```