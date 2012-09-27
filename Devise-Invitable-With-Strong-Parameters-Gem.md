With the strong parameters gem there must be a little more configuration.  So, in order to get it working for me this is what I did:

First, Generate a controller to handle the requests:

>> rails g controller users/invitations

After that populate it with the following:

```rb

class Users::InvitationsController < Devise::InvitationsController
    def edit
      #This may be required to override strong parameters
        if params[:invitation_token] && self.resource = resource_class.to_adapter.find_first( :invitation_token => allowed_params[:invitation_token] )
          render :edit
        else
          set_flash_message(:alert, :invitation_token_invalid)
          redirect_to after_sign_out_path_for(resource_name)
        end
    end

    def update
    self.resource = resource_class.accept_invitation!(allowed_params[:user])

    if resource.errors.empty?
      set_flash_message :notice, :updated
      sign_in(resource_name, resource)
      respond_with resource, :location => after_accept_path_for(resource)
    else
      respond_with_navigational(resource){ render :edit }
    end
  end
  
private

  def allowed_params
    params.permit(:utf8,:authenticity_token,:invitation_token, :_method, {user:[:invitation_token,:password,:password_confirmation]}, :commit, :action, :controller)
  end
end
```

Last, but not least make sure to add the following to your devise_for in routes:

```rb
:controllers=>{":invitations" => "users/invitations"}
```

and something like this to:

```rb
 resources :users do
    match "resend_invite"=>"users#resend_invite",:as=>"resend_invite"
    resources :invitations
  end
```

Mine looks like:
```rb
devise_for :users, :path_prefix => "d", :controllers=>{:sessions=>"sessions",:invitations => "users/invitations"}

 resources :users do
    match "resend_invite"=>"users#resend_invite",:as=>"resend_invite"
    resources :invitations
  end
```