# SokishiX Chat Application - Development Wiki

# 📚 Table of Contents

- [Sprint Meeting 1: Project Overview](#sprint-meeting-1-project-overview)
- [Sprint Meeting 2: PHP Fundamentals](#sprint-meeting-2-php-fundamentals)
  - [User Story 1: PHP Syntax](#user-story-1-php-syntax)
  - [User Story 2: PHP-Programming-Control](#user-story-2-php-programming-control)
  - [User Story 3: Methods in PHP](#user-story-3-methods-in-php)
  - [User Story 4: PHP in Web Application Development](#user-story-4-php-in-web-application-development)
- [Sprint Meeting 3: Laravel Framework & MVC](#sprint-meeting-3-laravel-framework--mvc)
  - [User Story 5: Routes](#user-story-5-routes)
  - [User Story 6: Controllers](#user-story-6-controllers)
  - [User Story 7: Views (Blade Templates)](#user-story-7-views-blade-templates)
- [Sprint Meeting 4: Database & ORM](#sprint-meeting-4-database--orm)
- [Sprint Meeting 5: Security & Middleware](#sprint-meeting-5-security--middleware)
- [Sprint Meeting 6: Real-time Features](#sprint-meeting-6-real-time-features)
- [Sprint Meeting 7: RESTful API](#sprint-meeting-7-restful-api)
- [Sprint Meeting 8: Advanced Features](#sprint-meeting-8-advanced-features)
- [Sprint Meeting 9: Performance & Optimization](#sprint-meeting-9-performance--optimization)
- [Ảnh demo ứng dụng](#ảnh-demo-ứng-dụng)
- [Conclusion](#conclusion)

## Sprint Meeting 1: Project Overview

* Review project architecture and real-time chat functionality
* OK

## Sprint Meeting 2: PHP Fundamentals

### User Story 1: PHP Syntax

As a beginner PHP learner I want to know that a PHP script always starts with `<?php` so that I can write valid PHP code that runs correctly.

**Acceptance Criteria:**
- PHP code must begin with `<?php` tag
- PHP code must end with `?>` tag (optional for pure PHP files)
- Code runs without syntax error in PHP interpreter

**Example from SokishiX Chat App:**

```php
<?php
// User authentication example from AuthController
$user = auth()->user();
echo "Welcome " . $user->name . "<br>";

$isOnline = $user->is_online ?? false;
if ($isOnline) {    
    echo "User is currently online<br>";
} else {
    echo "User is offline<br>";
}

$messageCount = Message::where('to', $user->_id)->count();
echo "Total messages received: $messageCount<br>";
?>
```

### User Story 2: PHP Programming Control

As a PHP programmer I want to use programming control structures like if, else, switch, for, while, and foreach so that I can control the flow of my application based on conditions and loops.

**Acceptance Criteria:**
- Developer can implement conditional branching using if/else/switch
- Developer can iterate through collections with for, while, foreach
- Control structures execute correctly and produce expected output

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use App\Models\User;

class ChatController extends Controller
{
    public function getMessages()
    {
        $userId = auth()->user()->_id;
        $output = '';

        // If-else for user status
        if ($userId) {
            $output .= "User authenticated successfully.<br>";
        } else {
            $output .= "User not authenticated.<br>";
        }

        // For loop for message processing
        $output .= "Recent messages: ";
        $messages = Message::where('to', $userId)->limit(5)->get();
        foreach ($messages as $message) {
            $output .= $message->text . " ";
        }

        // Foreach for friend list
        $friends = User::where('_id', '!=', $userId)->get();
        $output .= "<br>Friends: ";
        foreach ($friends as $friend) {
            $output .= $friend->name . " ";
        }

        return $output;
    }
}
?>
```

### User Story 3: Methods in PHP

As a PHP developer I want to define and use functions/methods in my code so that I can reuse logic, keep my code modular, and improve maintainability.

**Acceptance Criteria:**
- Functions can be defined using function keyword
- Functions accept parameters and return values correctly
- Functions can be reused multiple times within the program

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use App\Models\User;

class ChatController extends Controller
{
    public function index()
    {
        $userId = auth()->user()->_id;
        $output = '';

        // Authentication check
        if ($userId) {
            $output .= "User authenticated successfully.<br>";
        } else {
            $output .= "User not authenticated.<br>";
        }

        // Message processing
        $output .= "Recent messages: ";
        $messages = Message::where('to', $userId)->limit(5)->get();
        foreach ($messages as $message) {
            $output .= $message->text . " ";
        }
        $output .= "<br>";

        // Friend list processing
        $friends = User::where('_id', '!=', $userId)->get();
        $output .= "Friends: ";
        foreach ($friends as $friend) {
            $output .= $friend->name . " ";
        }
        $output .= "<br>";

        // Using MessageService
        $messageService = new MessageService();
        $output .= "Unread count: " . $messageService->getUnreadCount($userId) . "<br>";
        $output .= "Total messages: " . $messageService->getTotalMessages($userId);

        return $output;
    }
}

class MessageService {
    public function getUnreadCount($userId) {
        return Message::where('to', $userId)->where('read', false)->count();
    }

    public function getTotalMessages($userId) {
        return Message::where('to', $userId)->count();
    }
}
?>
```

### User Story 4: PHP in Web Application Development

As a web developer I want to integrate PHP with HTML, CSS, and databases so that I can build dynamic and interactive web applications that respond to user input.

**Acceptance Criteria:**
- PHP can be embedded inside HTML and executed on the server
- PHP can connect to a database (MongoDB) and retrieve/store data
- The web app displays dynamic content based on user input
- Output is rendered correctly in the browser

## Sprint Meeting 3: Laravel Framework & MVC

### User Story 5: Routes

**Nội dung:**
Route (định tuyến) là cách ánh xạ (mapping) một URL tới một hàm xử lý (controller/action) trong ứng dụng web Laravel.

**Example from SokishiX Chat App:**

```php
<?php
// routes/web.php

// Authentication routes
Route::get('/login', [AuthController::class, 'showLoginForm'])->name('login');
Route::post('/login', [AuthController::class, 'login'])->name('login.action');
Route::get('/register', [AuthController::class, 'showRegisterForm'])->name('register');
Route::post('/register', [AuthController::class, 'register'])->name('register.action');

// Protected chat routes
Route::middleware('auth')->group(function () {
    // Friends system
    Route::get('/friends/search', [FriendsController::class, 'search']);
    Route::post('/friends/send', [FriendsController::class, 'send']);
    Route::get('/friends/incoming', [FriendsController::class, 'incoming']);
    Route::get('/friends/outgoing', [FriendsController::class, 'outgoing']);
    Route::post('/friends/respond', [FriendsController::class, 'respond']);
    Route::get('/friends', [FriendsController::class, 'friends']);
    Route::post('/friends/unfriend', [FriendsController::class, 'unfriend']);
    
    // Chat routes
    Route::get('/contacts', [ContactsController::class, 'get']);
    Route::get('/contacts/preload', [ContactsController::class, 'preloadConversations']);
    Route::post('/conversation/send', [ContactsController::class, 'send']);
    Route::get('/conversation/{id}', [ContactsController::class, 'getMessagesFor']);
    
    // WebSocket routes
    Route::get('/websocket/info', [WebSocketController::class, 'getConnectionInfo']);
    Route::post('/websocket/test', [WebSocketController::class, 'testConnection']);
    Route::post('/websocket/typing', [WebSocketController::class, 'sendTyping']);
    Route::post('/websocket/read', [WebSocketController::class, 'markMessageRead']);
    Route::post('/websocket/online', [WebSocketController::class, 'setOnlineStatus']);
});
?>
```

### User Story 6: Controllers

**Nội dung:**
Controllers xử lý logic nghiệp vụ, nhận request từ routes và trả về response cho client.

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use App\Models\User;
use App\Events\NewMessage;
use Illuminate\Http\Request;

class ContactsController extends Controller
{
    public function get()
    {
        $userId = auth()->user()->_id;
        
        // Get friends list for chat
        $accepted = FriendRequest::where(function($q) use ($userId) {
                $q->where('from_user_id', (string)$userId)->orWhere('to_user_id', (string)$userId);
            })
            ->where('status', 'accepted')
            ->get();

        $friendIds = [];
        foreach ($accepted as $row) {
            $friendIds[] = $row->from_user_id == (string)$userId ? $row->to_user_id : $row->from_user_id;
        }

        $contacts = User::whereIn('_id', $friendIds)
            ->select(['_id', 'name', 'email', 'profile_image'])
            ->get();

        return response()->json($contacts);
    }

    public function send(Request $request)
    {
        $request->validate([
            'contact_id' => 'required|string',
            'text' => 'required|string|max:1000',
        ]);

        $message = Message::create([
            'from' => (string) auth()->user()->_id,
            'to' => (string) $request->contact_id,
            'text' => (string) $request->text,
            'read' => false
        ]);

        broadcast(new NewMessage($message));

        return response()->json($message);
    }
}
?>
```

### User Story 7: Views (Blade Templates)

**Example from SokishiX Chat App:**

```php
<!-- resources/views/layouts/app.blade.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title') - SokishiX Chat</title>
    <link href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css" rel="stylesheet" />
    <script src="https://cdn.jsdelivr.net/gh/alpinejs/alpine@v2.8.2/dist/alpine.min.js"></script>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css">
</head>
<body>
    <div class="flex flex-row">
        <div class="w-64 h-screen bg-blue-800 sticky top-0 text-white">
            <div class="p-4 text-center text-xl font-bold">SokishiX</div>
            <a href="{{ route('home') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-house-door-fill"></i> Home
            </a>
            <a href="{{ route('friends') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-people-fill"></i> Friends
            </a>
            <div class="my-4"></div>
            <a href="{{ route('logout') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-box-arrow-in-right"></i> Logout
            </a>
        </div>
        <div class="flex-1 p-8">
            @yield('contents')
        </div>
    </div>
</body>
</html>
```

## Sprint Meeting 4: Database & ORM

### User Story 8: Model Database

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use App\Models\BaseMongoModel as Model;

class Message extends Model
{
    protected $guarded = [];
    protected $connection = 'mongodb';
    protected $primaryKey = '_id';
    protected $keyType = 'string';
    public $incrementing = false;
    use HasFactory;

    protected $fillable = [
        'from',
        'to', 
        'text',
        'read',
        'attachment_url',
        'attachment_type',
        'attachment_name',
        'attachment_size'
    ];

    protected $dates = ['created_at', 'updated_at'];
    public $timestamps = true;

    public function fromContact()
    {
        return $this->belongsTo(User::class, 'from', '_id');
    }

    public function toContact()
    {
        return $this->belongsTo(User::class, 'to', '_id');
    }
}
?>
```

### User Story 9: MongoDB Integration

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Models;

use Jenssegers\Mongodb\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    protected $connection = 'mongodb';
    protected $primaryKey = '_id';
    protected $keyType = 'string';
    public $incrementing = false;
    public $timestamps = false;

    protected $fillable = [
        'name',
        'username',
        'email',
        'phone',
        'password',
        'profile_image',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    public function getAvatarUrl(array $transformations = []): string
    {
        if ($this->profile_image && CloudinaryService::isCloudinaryUrl($this->profile_image)) {
            return CloudinaryService::transformFullUrl($this->profile_image, $transformations);
        }
        return CloudinaryService::getDefaultAvatarUrl();
    }
}
?>
```

### User Story 10: CRUD Operations

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use Illuminate\Http\Request;

class MessageController extends Controller
{
    // Create
    public function store(Request $request)
    {
        $message = Message::create([
            'from' => auth()->user()->_id,
            'to' => $request->contact_id,
            'text' => $request->text,
            'read' => false
        ]);
        return response()->json($message);
    }

    // Read
    public function index()
    {
        $messages = Message::where('to', auth()->user()->_id)
            ->orderBy('created_at', 'desc')
            ->get();
        return response()->json($messages);
    }

    // Update
    public function markAsRead($id)
    {
        $message = Message::find($id);
        $message->update(['read' => true]);
        return response()->json($message);
    }

    // Delete
    public function destroy($id)
    {
        $message = Message::find($id);
        $message->delete();
        return response()->json(['message' => 'Message deleted']);
    }
}
?>
```

## Sprint Meeting 5: Security & Middleware

### User Story 11: Middleware

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class CheckOnlineStatus
{
    public function handle(Request $request, Closure $next)
    {
        if (auth()->check()) {
            // Update user's last seen timestamp
            auth()->user()->update(['last_seen' => now()]);
        }
        
        return $next($request);
    }
}
?>
```

### User Story 12: Authentication

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use App\Models\User;

class AuthController extends Controller
{
    public function login(Request $request)
    {
        $credentials = $request->validate([
            'email' => 'required|email',
            'password' => 'required'
        ]);

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();
            return redirect()->intended('/home');
        }

        return back()->withErrors([
            'email' => 'The provided credentials do not match our records.',
        ]);
    }

    public function register(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'username' => 'required|string|max:255|unique:users',
            'email' => 'required|string|email|max:255|unique:users',
            'password' => 'required|string|min:8|confirmed',
        ]);

        $user = User::create([
            'name' => $validated['name'],
            'username' => $validated['username'],
            'email' => $validated['email'],
            'password' => bcrypt($validated['password']),
        ]);

        Auth::login($user);
        return redirect('/home');
    }

    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('login');
    }
}
?>
```

## Sprint Meeting 6: Real-time Features

### User Story 13: WebSocket Implementation

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Services;

class WebSocketService
{
    public function init()
    {
        // Initialize WebSocket connection
        $this->connect();
    }

    public function sendMessage($message)
    {
        // Send message via WebSocket
        $this->broadcast('new_message', $message);
    }

    public function sendTyping($userId, $contactId)
    {
        // Send typing indicator
        $this->broadcast('typing', [
            'user_id' => $userId,
            'contact_id' => $contactId
        ]);
    }
}
?>
```

### User Story 14: Real-time Events

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class NewMessage implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public $message;

    public function __construct($message)
    {
        $this->message = $message;
    }

    public function broadcastOn()
    {
        return new PrivateChannel('chat.' . $this->message->to);
    }
}
?>
```

## Sprint Meeting 7: RESTful API

### User Story 15: RESTful API (GET)

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use App\Models\User;

class ApiController extends Controller
{
    public function getMessages()
    {
        $messages = Message::where('to', auth()->user()->_id)
            ->orderBy('created_at', 'desc')
            ->get();
        
        return response()->json($messages, 200);
    }

    public function getContacts()
    {
        $contacts = User::where('_id', '!=', auth()->user()->_id)
            ->select(['_id', 'name', 'email', 'profile_image'])
            ->get();
        
        return response()->json($contacts, 200);
    }
}
?>
```

### User Story 16: RESTful API (POST)

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use Illuminate\Http\Request;

class ApiController extends Controller
{
    public function sendMessage(Request $request)
    {
        $validated = $request->validate([
            'contact_id' => 'required|string',
            'text' => 'required|string|max:1000',
        ]);

        $message = Message::create([
            'from' => auth()->user()->_id,
            'to' => $validated['contact_id'],
            'text' => $validated['text'],
            'read' => false
        ]);

        return response()->json($message, 201);
    }
}
?>
```

### User Story 17: RESTful API (PUT)

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;
use Illuminate\Http\Request;

class ApiController extends Controller
{
    public function updateMessage(Request $request, $id)
    {
        $message = Message::find($id);
        
        if (!$message) {
            return response()->json(['message' => 'Message not found'], 404);
        }

        $validated = $request->validate([
            'text' => 'required|string|max:1000',
        ]);

        $message->update($validated);
        
        return response()->json($message, 200);
    }
}
?>
```

### User Story 18: RESTful API (DELETE)

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Http\Controllers;

use App\Models\Message;

class ApiController extends Controller
{
    public function deleteMessage($id)
    {
        $message = Message::find($id);
        
        if (!$message) {
            return response()->json(['message' => 'Message not found'], 404);
        }

        $message->delete();
        
        return response()->json(['message' => 'Message deleted successfully'], 200);
    }
}
?>
```

## Sprint Meeting 8: Advanced Features

### User Story 19: File Upload & Cloudinary Integration

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Services;

class CloudinaryService
{
    public static function uploadMessageAttachment($file, $userId)
    {
        // Upload file to Cloudinary
        $result = cloudinary()->upload($file->getRealPath(), [
            'folder' => "chat_attachments/{$userId}",
            'resource_type' => 'auto'
        ]);

        return [
            'success' => true,
            'url' => $result->getSecurePath(),
            'public_id' => $result->getPublicId()
        ];
    }

    public static function getDefaultAvatarUrl()
    {
        return 'https://res.cloudinary.com/your-cloud/image/upload/v1/default_avatar.png';
    }
}
?>
```

### User Story 20: Caching System

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Services;

class CacheService
{
    public static function cacheMessages($userId, $contactId, $messages)
    {
        $key = "messages_{$userId}_{$contactId}";
        cache()->put($key, $messages, 300); // 5 minutes
    }

    public static function getCachedMessages($userId, $contactId)
    {
        $key = "messages_{$userId}_{$contactId}";
        return cache()->get($key);
    }

    public static function clearMessageCaches($userId, $contactId)
    {
        $key = "messages_{$userId}_{$contactId}";
        cache()->forget($key);
    }
}
?>
```

## Sprint Meeting 9: Performance & Optimization

### User Story 21: Performance Monitoring

**Example from SokishiX Chat App:**

```php
<?php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\Message;
use App\Models\User;

class PerformanceStats extends Command
{
    protected $signature = 'chat:performance-stats';
    protected $description = 'Display chat application performance statistics';

    public function handle()
    {
        $totalUsers = User::count();
        $totalMessages = Message::count();
        $unreadMessages = Message::where('read', false)->count();
        
        $this->info("Total Users: {$totalUsers}");
        $this->info("Total Messages: {$totalMessages}");
        $this->info("Unread Messages: {$unreadMessages}");
    }
}
?>
```

---
## Ảnh demo ứng dụng
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/abda884c-0131-41ee-9dd8-4b40a7ea4766" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c0617962-ce11-49d4-80bd-05cf324ec859" />
<img width="1911" height="1068" alt="image" src="https://github.com/user-attachments/assets/7612251b-5dd4-47a9-802d-ccafb2afa7ac" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/6461a4da-690b-4f4b-ac27-bbe96ddaff10" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/dbf5566f-20b2-46af-8d40-996da56e0dee" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c433bed8-ade8-42b8-9b47-ce103119be80" />


## Conclusion

This wiki documents the development journey of the SokishiX Chat Application, a real-time Laravel-based chat system with MongoDB integration, WebSocket support, and modern web technologies. The application demonstrates various PHP and Laravel concepts through practical implementation of a complete chat system.

**Key Features Implemented:**
- Real-time messaging with WebSocket
- User authentication and authorization
- Friend request system
- File upload with Cloudinary integration
- MongoDB database integration
- RESTful API endpoints
- Caching system for performance
- Modern Vue.js frontend
- Docker containerization

**Technologies Used:**
- PHP 8.2 with Laravel 10
- MongoDB with Jenssegers MongoDB package
- Vue.js 3 with Alpine.js
- Tailwind CSS for styling
- Cloudinary for file storage
- Docker for containerization
- WebSocket for real-time communication
