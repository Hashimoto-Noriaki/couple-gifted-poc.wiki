RSpecでモデルのバリデーションやアソシエーションを簡潔
  に書けるようにするgemです。                                               
                                                                            
  例えば、これが：                                                          
  it 'nicknameが必須である' do                                              
    user = build(:user, nickname: nil)                                      
    expect(user).not_to be_valid                                            
  end                                                                       
                                                                            
  これになります：                        
  it { should validate_presence_of(:nickname) }                             
                                                                            
  今回の user_spec.rb で使っています。