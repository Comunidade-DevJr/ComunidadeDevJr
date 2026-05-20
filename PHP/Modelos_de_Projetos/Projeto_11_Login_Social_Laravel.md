# Projeto 11: Login Social com Laravel Socialite (OAuth2 - Google/Facebook)

O ecossistema PHP moderno é dominado por frameworks como o **Laravel**. Este projeto guiará o estudante na criação de um sistema de login moderno utilizando autenticação social (OAuth2) com Google ou Facebook, utilizando o pacote oficial **Laravel Socialite**.

## Requisitos Core

### 1. Estrutura do Projeto Laravel
Inicie um projeto Laravel 10/11 utilizando o Composer:
```bash
composer create-project laravel/laravel login-social-app
```
Instale um kit de autenticação simples para servir de base, como o **Laravel Breeze** (com suporte a Blade ou Vue/React):
```bash
composer require laravel/breeze --dev
php artisan breeze:install
```

### 2. Integração com Laravel Socialite
Instale o pacote oficial Laravel Socialite para gerenciar a comunicação OAuth2:
```bash
composer require laravel/socialite
```

### 3. Alteração no Banco de Dados (Migration)
A tabela `users` padrão do Laravel espera que o usuário faça login com e-mail e senha. Para permitir login social, crie uma migration para adicionar campos extras:
-   `social_id` (string, identificador único enviado pelo Google/Facebook).
-   `social_provider` (string, indica o provedor: "google" ou "facebook").
-   `password` (deve se tornar **nullable**, já que usuários de login social não terão senha local cadastrada).

### 4. Roteamento e Controllers
Crie um controller `Auth\SocialLoginController` para gerenciar o fluxo de autenticação:
-   `GET /auth/redirect/{provider}`: Redireciona o usuário para a tela de login do Google ou Facebook.
-   `GET /auth/callback/{provider}`: Recebe o retorno (callback) do provedor de autenticação contendo os dados do usuário logado.

No Controller, implemente a lógica que:
1.  Busca o usuário retornado pelo Socialite.
2.  Verifica se já existe um usuário com o mesmo `email` ou `social_id` no banco.
3.  Se existir, loga o usuário no Laravel (`Auth::login($user)`).
4.  Se não existir, cria um novo usuário no banco com os dados retornados e depois loga-o automaticamente, redirecionando para a Dashboard.

### 5. Configurações de Credenciais
Configure as credenciais e chaves do Google (Google Cloud Console) e Facebook (Meta for Developers) no arquivo `config/services.php`:
```php
'google' => [
    'client_id' => env('GOOGLE_CLIENT_ID'),
    'client_secret' => env('GOOGLE_CLIENT_SECRET'),
    'redirect' => env('GOOGLE_REDIRECT_URL'),
],
```
Insira as chaves correspondentes no arquivo `.env`.

---

## Dicas de Fluxo de Código
No Controller, o redirecionamento e tratamento do usuário se parecem com isto:

```php
use Laravel\Socialite\Facades\Socialite;
use App\Models\User;
use Illuminate\Support\Facades\Auth;

// Redireciona para o provedor
public function redirect($provider) {
    return Socialite::driver($provider)->redirect();
}

// Trata o retorno do provedor
public function callback($provider) {
    $socialUser = Socialite::driver($provider)->user();

    // Busca ou cria o usuário baseado no e-mail e provedor
    $user = User::firstOrCreate(
        ['email' => $socialUser->getEmail()],
        [
            'name' => $socialUser->getName(),
            'social_id' => $socialUser->getId(),
            'social_provider' => $provider,
            'password' => null // Sem senha local
        ]
    );

    Auth::login($user);

    return redirect('/dashboard');
}
```
