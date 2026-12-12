[controlador_de_servicios_web_auth_laravel.php](https://github.com/user-attachments/files/36264788/controlador_de_servicios_web_auth_laravel.php)
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

/**
 * Controlador de Servicios Web de Autenticación (API REST)
 * Proyecto: Sistema de Gestión de Citas Médicas y Odontológicas
 * Evidencia: GA7-220501096-AA5-EV01
 * Aprendiz: Jorge Luis Arévalo Caro (Ficha 3336049)
 */
class AuthController extends Controller
{
    /**
     * POST /api/auth/register
     * Servicio web para el registro de nuevos usuarios en el sistema.
     * Valida los campos obligatorios, verifica unicidad del correo y cifra la contraseña.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\JsonResponse
     */
    public function register(Request $request): JsonResponse
    {
        // Validación estricta de datos de entrada (Retorna 422 si falla)
        $validatedData = $request->validate([
            'name'     => ['required', 'string', 'min:3', 'max:100'],
            'email'    => ['required', 'string', 'email', 'max:120', 'unique:users,email'],
            'password' => ['required', 'string', 'min:8', 'confirmed'],
        ], [
            'name.required'      => 'El nombre completo es obligatorio.',
            'email.required'     => 'El correo electrónico es obligatorio.',
            'email.email'        => 'El formato del correo electrónico no es válido.',
            'email.unique'       => 'Este correo electrónico ya se encuentra registrado.',
            'password.required'  => 'La contraseña es obligatoria.',
            'password.min'       => 'La contraseña debe tener al menos 8 caracteres.',
            'password.confirmed' => 'La confirmación de la contraseña no coincide.',
        ]);

        // Creación del usuario encriptando la contraseña con bcrypt
        $user = User::create([
            'name'     => $validatedData['name'],
            'email'    => $validatedData['email'],
            'password' => Hash::make($validatedData['password']),
        ]);

        // Generación de token de acceso mediante Laravel Sanctum
        $token = $user->createToken('auth_token')->plainTextToken;

        return response()->json([
            'status'       => 'success',
            'message'      => 'Usuario registrado satisfactoriamente.',
            'access_token' => $token,
            'token_type'   => 'Bearer',
            'user'         => [
                'id'    => $user->id,
                'name'  => $user->name,
                'email' => $user->email,
            ],
        ], 201);
    }

    /**
     * POST /api/auth/login
     * Servicio web para el inicio de sesión y verificación de credenciales.
     * Devuelve mensaje de autenticación satisfactoria (200) o error de autenticación (401).
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\JsonResponse
     */
    public function login(Request $request): JsonResponse
    {
        // Validación de formato de entrada
        $credentials = $request->validate([
            'email'    => ['required', 'string', 'email'],
            'password' => ['required', 'string'],
        ], [
            'email.required'    => 'Debe ingresar su correo electrónico.',
            'email.email'       => 'El formato del correo no es válido.',
            'password.required' => 'Debe ingresar su contraseña.',
        ]);

        // Búsqueda del usuario en la base de datos MySQL
        $user = User::where('email', $credentials['email'])->first();

        // Verificación de existencia del usuario y coincidencia del hash de contraseña
        if (!$user || !Hash::check($credentials['password'], $user->password)) {
            return response()->json([
                'status'  => 'error',
                'message' => 'Error en la autenticación: usuario o contraseña incorrectos.',
            ], 401);
        }

        // Emisión de nuevo token de sesión
        $token = $user->createToken('auth_token')->plainTextToken;

        return response()->json([
            'status'       => 'success',
            'message'      => 'Autenticación satisfactoria.',
            'access_token' => $token,
            'token_type'   => 'Bearer',
            'user'         => [
                'id'    => $user->id,
                'name'  => $user->name,
                'email' => $user->email,
            ],
        ], 200);
    }

    /**
     * POST /api/auth/logout
     * Servicio web auxiliar para cerrar la sesión actual revocando el token activo.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\JsonResponse
     */
    public function logout(Request $request): JsonResponse
    {
        $request->user()->currentAccessToken()->delete();

        return response()->json([
            'status'  => 'success',
            'message' => 'Sesión cerrada correctamente.',
        ], 200);
    }
}
