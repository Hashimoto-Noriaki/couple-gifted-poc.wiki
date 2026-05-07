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