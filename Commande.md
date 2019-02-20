Passer un membre en administrateur:
php artisan tinker
use Parking\User;
User::where('email', '...@...')->update(['type' => 'admin']);