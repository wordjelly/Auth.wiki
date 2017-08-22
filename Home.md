#Checklist for creating a new model

- Include the Auth::UserConcern
- Create a parameter sanitizer, and place it in lib/model_name/parameter_sanitizer.rb, it should look like the following

`

    class User::ParameterSanitizer < Devise::ParameterSanitizer

      def initialize(resource_class, resource_name, params)

        super(resource_class, resource_name, params)

  	    permit(:sign_up, keys: Auth.configuration.auth_resources[resource_class.to_s][:login_params] + [:name])

  	    permit(:account_update, keys: Auth.configuration.auth_resources[resource_class.to_s][:login_params] + [:name])

      end

    end
`
- In the preinitializer file specify the key __:login_params__ , this can be either just [:email], or [:email,:additional_login_param]
