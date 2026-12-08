# Changelog

## [2.1.2] - 2026-12-08

### Fixed

- Corregido el inicio duplicado de sesiones PHP en Session::start() cuando la aplicación anfitriona ya había iniciado una sesión.

- Sustituido el indicador interno `$sessionStarted` por `session_status()` para comprobar el estado real de la sesión.

- Mejorado el manejo de sesiones deshabilitadas o que no pueden iniciarse, mediante excepciones RuntimeException.

## [2.1.1] - 2026-06-09

### Fixed

- Corregido el envío del correo de verificación OTP durante `login()` y `resendOtp()` cuando está activada la autenticación en dos pasos.

- Unificado el envío de estos correos mediante `DulceMail::sendOtpEmail()`, reutilizando la plantilla OTP configurable y la constante `DULCE_AUTH_EMAIL_FROM`.

## [2.1.0] - 2026-06-09

### Added
- Implementación de la verificación en dos pasos (OTP por email).
  - Nuevos métodos en `Auth.php`: `generateOtpCode()`, `verifyOtp()`, `resendOtp()`.
  - Nuevos métodos en `DulceMail.php`: `sendOtpEmail()` y `sendOtpTemplate()`.
  - Nuevo archivo de configuración `otp_email.json` para personalizar el contenido del email OTP y el mensaje en pantalla.
  - Nuevas constantes de configuración en `config.php` para activar/desactivar la 2FA por email y definir expiración del OTP.

## [2.0.2] - 2025-07-28

### Fixed
- Corregido el tipo nullable explícito del parámetro `$previous` en múltiples clases de excepción para evitar advertencias deprecadas en PHP 8.1 y superior.

## [2.0.1] - 2025-06-04

### Fixed
- Corregidas las claves del array de conexión en `Bootstrap.php` (de `'dulce_auth_driver'` a `'driver'`, etc.) para compatibilidad con Eloquent.
- Corregida la sección de *Archivo config* y *Archivo configuración de la base de datos* del archivo `README.md`.

## [2.0.0] - 2025-06-04

### Changed

- Renombradas todas las constantes globales para incluir el prefijo `DULCE_AUTH_`, con el fin de evitar colisiones en entornos compartidos.

Ejemplos:
  - `BASE_DIR` → `DULCE_AUTH_BASE_DIR`
  - `DRIVER` → `DULCE_AUTH_DRIVER`
  - `CONFIG_PATH` → `DULCE_AUTH_CONFIG_PATH`
  - ...

### Removed

- Eliminadas las constantes globales sin prefijo (`BASE_DIR`, `DRIVER`, etc.), lo cual rompe compatibilidad con versiones anteriores.

## [1.0.0] - 2025-04-06

### Added

- Reinicio del proyecto con estructura limpia.
- Código reorganizado desde cero con las mejoras realizadas hasta ahora.




