# Laravel hexagonal y DDD

## Creación del entorno de trabajo
### Construcción del proyecto en blanco
1. Estructura de archivos
```bash
/laravel-docker
├── docker/
│   ├── nginx/
│   │   └── default.conf
│   └── Dockerfile
└── docker-compose.yml
```

2. Crear los archivos:
+ **docker/Dockerfile**:
```Dockerfile
FROM php:8.3-fpm

# Argumentos definidos en docker-compose.yml
ARG user
ARG uid

# 1. Instalar dependencias del sistema
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    # Limpiar caché para reducir tamaño de imagen
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 2. Instalar extensiones de PHP requeridas por Laravel
RUN docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd

# 3. Obtener el último Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# 4. Instalar Node.js y npm (Versión LTS 20)
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs

# 5. Crear usuario del sistema para ejecutar comandos Composer y Artisan
# Esto es CRÍTICO en Linux/WSL para evitar problemas de permisos de root
RUN useradd -G www-data,root -u $uid -d /home/$user $user
RUN mkdir -p /home/$user/.composer && \
    chown -R $user:$user /home/$user

# 6. Establecer directorio de trabajo
WORKDIR /var/www

USER $user
```

+ **docker/nginx/default.conf**:
```conf
server {
    listen 80;
    index index.php index.html;
    server_name localhost;
    root /var/www/public;
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }
}
```

+ **docker-compose.yml (Opción 1)**:
```yml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
      args:
        user: wsl_user
        uid: 1000 # Generalmente el primer usuario en WSL es 1000
    image: laravel-ddd-app
    container_name: laravel-ddd-app
    restart: unless-stopped
    working_dir: /var/www
    volumes:
      - ./:/var/www
    networks:
      - laravel-ddd

  nginx:
    image: nginx:alpine
    container_name: laravel-ddd-nginx
    restart: unless-stopped
    ports:
      # Mapeamos puerto 80 del contenedor al 8080 del host para evitar conflictos
      - "8080:80"
    volumes:
      - ./:/var/www
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app
    networks:
      - laravel-ddd

networks:
  laravel-ddd:
    driver: bridge
```

3. Levantar entorno:
    ```bash
    docker compose up -d --build
    ```

4. Entra en la terminal del contenedor:
    ```bash
    docker exec -u root -it app bash
    # o
    docker compose exec -u root -it app bash
    ```

5. Crea el proyecto en una carpeta temporal:
    ```bash
    composer create-project laravel/laravel temp_app
    ```

6. Mover los archivos a la raíz y borra la carpeta temporal:
    ```bash
    mv temp_app/* .
    mv temp_app/.env .
    mv temp_app/.editorconfig .
    mv temp_app/.git* .
    rm -rf temp_app
    exit
    ```

7. Estructura final del proyecto:
    ```
    /laravel-docker
    ├── app/
    ├── bootstrap/
    ├── config/
    ├── docker/           <-- Tu carpeta original de configuración
    ├── public/
    ├── vendor/
    ├── .env              <-- Archivo importante movido
    ├── docker-compose.yml <-- Tu archivo original
    ├── artisan
    ├── composer.json
    └── ... (resto de archivos de Laravel)    
    ```
8. Crear base de datos: **hexagonal**.

8. Asegurar permisos de escritura:
    ```bash
    docker compose exec -u root app chmod -R 777 storage bootstrap/cache
    docker compose exec -u root app chown -R wsl_user:www-data storage bootstrap/cache
    docker compose exec -u root app chmod -R ug+w storage bootstrap/cache
    sudo chown -R petrix:petrix .    
    ```

9. Configurar el .env:
    ```env
    APP_URL=http://laravel-ddd.test:8080
    # ,,,
    DB_CONNECTION=mysql    
    DB_HOST=host.docker.internal    # host.docker.internal apunta a tu máquina Windows/WSL desde dentro de Docker    
    DB_PORT=5306                    # El puerto de tu bd
    DB_DATABASE=nombre_de_tu_bd_local
    DB_USERNAME=tu_usuario_local
    DB_PASSWORD=tu_password_local    
    ```

10. Configuración de Hosts (blanco.test):
    ``` title="C:\Windows\System32\drivers\etc\hosts"
    127.0.0.1 laravel-ddd.test
    ```
    + **Nota**: Abrir Bloc de notas como Administrador.
    + http://laravel-ddd.test:8080

12. Subir el proyecto a GitHub:
    ```bash
    git init
    git add .
    git commit -m "Proyecto Laravel en blanco"
    git branch -M main
    git remote add origin git@github.com:petrix12/laravel_ddd2025.git
    git push -u origin main
    ```
    + **Nota**: previamente es necesario vrear un repositorio en GitHub

## Preparación del proyecto
1. Eliminar las migraciones presentes en **database/migrations**.
2. Ingresar al contenedor:
    ```bash
    docker compose exec -u root -it app bash
    ```
3. Ejecutar las siguientes migraciones:
    ```bash
    php artisan make:migration users_table
    php artisan make:migration tasks_table
    ```
4. Establecer los métodos up y down de la tabla **users**:
    ```php
    // ...
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('user_name', 45);
            $table->string('first_name', 45);
            $table->string('last_name', 45);
            $table->string('email', 125)->unique();
            $table->string('password', 125);
            $table->timestamps();
        });
    }
    // ...
    public function down(): void
    {
        Schema::drop('users');
    }
    // ...
    ```
5. Establecer los métodos up y down de la tabla **tasks**:
    ```php
    // ...
    public function up(): void
    {
        Schema::create('tasks', function (Blueprint $table) {
            $table->increments('id');
            $table->string('task', 45);
            $table->text('description');
            $table->integer('status');
            $table->integer('user_id')->unsigned();
            $table->foreign('user_id')->references('id')->on('users');
            $table->timestamps();
        });
    }
    // ...
    public function down(): void
    {
        Schema::drop('tasks');
    }
    // ...    
    ```
6. Ejecutar migraciones:
    ```bash
    php artisan migrate
    ```

## Poblar la base de datos con datos de prueba
1. Crear seeders:
    ```bash
    php artisan make:seeder UserSeeder
    php artisan make:seeder TaskSeeder
    ```
2. Programar seeder **UserSeeder**:
    ```php
    <?php

    namespace Database\Seeders;

    use Illuminate\Database\Console\Seeds\WithoutModelEvents;
    use Illuminate\Database\Seeder;
    use Illuminate\Support\Facades\DB; 
    use Carbon\Carbon;
    use Illuminate\Support\Str;

    class UserSeeder extends Seeder
    {
        /**
        * Run the database seeds.
        */
        public function run(): void
        {
            for ($index = 0; $index < 11; $index++) {
                DB::table('users')->insert([
                    'user_name' => 'default' . $index,
                    'first_name' => 'default',
                    'last_name' => 'default',
                    'email' => Str::random(10) .'@default.com',
                    'password' => password_hash('default', PASSWORD_DEFAULT),
                    'created_at' => Carbon::now(),
                    'updated_at' => Carbon::now()
                ]);
            }
        }
    }    
    ```
3. Programar seeder **TaskSeeder**:
    ```php
    <?php

    namespace Database\Seeders;

    use Illuminate\Database\Console\Seeds\WithoutModelEvents;
    use Illuminate\Database\Seeder;
    use Illuminate\Support\Facades\DB; 
    use Carbon\Carbon;
    use Illuminate\Support\Str;

    class TaskSeeder extends Seeder
    {
        /**
        * Run the database seeds.
        */
        public function run(): void
        {
            for ($index = 0; $index < 11; $index++) {
                DB::table('tasks')->insert([
                    'task' => Str::random(10),
                    'description' => Str::random(20),
                    'status' => 1,
                    'user_id' => rand(1, 5),
                    'created_at' => Carbon::now(),
                    'updated_at' => Carbon::now()
                ]);
            }
        }
    }    
    ```
4. Modificar **database/seeders/DatabaseSeeder.php**:
    ```php
    <?php

    namespace Database\Seeders;

    use App\Models\User;
    use Illuminate\Database\Console\Seeds\WithoutModelEvents;
    use Illuminate\Database\Seeder;
    use Database\Seeders\{UserSeeder, TaskSeeder};

    class DatabaseSeeder extends Seeder
    {
        use WithoutModelEvents;

        /**
        * Seed the application's database.
        */
        public function run(): void
        {
            $this->call([
                UserSeeder::class,
                TaskSeeder::class
            ]);
        }
    }    
    ```
5. Ejecutar los seeder:
    ```bash
    php artisan db:seed
    ```
6. mmm























## ------------------------------------- NO DOCUMENTAR POR AHORA

### Cambiar el color del prompt de un contenedor
1. Temporal:
    ```bash
    export PS1="\[\e[32m\]\u@\h:\w\$ \[\e[0m\]"
    ```
2. Semi permanente (mientras viva el contenedor):
    ```bash
    echo 'export PS1="\[\e[32m\]\u@\h:\w\$ \[\e[0m\]"' >> ~/.bashrc
    root@b4afd7849925:/var/www$ source ~/.bashrc
    ```
3. Permanente:
    ```Dockerfile
    # En tu Dockerfile, agrega esta línea:
    RUN echo 'export PS1="\[\e[33m\]\u@\h:\w\$ \[\e[0m\]"' >> /root/.bashrc

    # Si tu contenedor usa otro usuario, por ejemplo www-data, agrega también:
    RUN echo 'export PS1="\[\e[33m\]\u@\h:\w\$ \[\e[0m\]"' >> /home/www-data/.bashrc

    # Ejemplo completo:
    FROM php:8.2-fpm

    RUN echo 'export PS1="\[\e[32m\]\u@\h:\w\$ \[\e[0m\]"' >> /root/.bashrc
    ```
+ Colores disponibles:

Color       | Código
------------|------------
Negro       | \[\e[30m\]
Rojo	    | \[\e[31m\]
Verde	    | \[\e[32m\]
Amarillo    | \[\e[33m\]
Azul	    | \[\e[34m\]
Magenta	    | \[\e[35m\]
Cyan	    | \[\e[36m\]
Blanco	    | \[\e[37m\]


### Fragmentos huerfanos
11. Instalar autenticación (login, registro, logout):
    + Para ingresar en la terminal del contenedor:
        ```bash
        docker exec -u root -it app bash
        # o
        docker compose exec -u root -it app bash
        ```
    + Laravel Breeze
        ```bash
        composer require laravel/breeze --dev
        php artisan breeze:install
        npm install
        npm run build
        php artisan migrate
        ```
    + Laravel Jetstream
        ```bash
        # Instalar Jetstream
        composer require laravel/jetstream
        
        # Elegir stack (Inertia o Livewire)
        # Livewire + Blade:
        # php artisan jetstream:install livewire
        # Inertia + Vue:
        php artisan jetstream:install inertia

        # Instalar dependencias front
        npm install
        npm run build

        # php artisan migrate
        php artisan migrate
        ```

