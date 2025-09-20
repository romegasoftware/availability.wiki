# Basic Usage

Common patterns and examples for everyday use.

## Setting Up a Model

### Basic Setup

```php
use RomegaSoftware\Availability\Traits\HasAvailability;
use RomegaSoftware\Availability\Support\Effect;

class Resource extends Model
{
    use HasAvailability;
    
    protected $fillable = [
        'name',
        'availability_default',
        'availability_timezone',
    ];
    
    protected $casts = [
        'availability_default' => Effect::class,
    ];
}
```

### Implementing the Interface (Alternative)

Instead of using the trait, you can implement the interface directly:

```php
use RomegaSoftware\Availability\Contracts\AvailabilitySubject;

class Resource extends Model implements AvailabilitySubject
{
    public function availabilityRules()
    {
        return $this->morphMany(
            config('availability.models.rule'),
            'subject'
        );
    }
    
    public function getAvailabilityTimezone(): string
    {
        return $this->timezone ?? config('app.timezone');
    }
    
    public function getAvailabilityDefaultEffect(): Effect
    {
        return $this->default_availability ?? Effect::Allow;
    }
}
```

## Common Scenarios

### Business Hours

```php
// Open Monday-Friday, 9 AM to 5 PM
$business->availabilityRules()->createMany([
    [
        'type' => 'weekdays',
        'config' => ['days' => [1, 2, 3, 4, 5]],
        'effect' => Effect::Allow,
        'priority' => 10,
        'enabled' => true,
    ],
    [
        'type' => 'time_of_day',
        'config' => ['from' => '09:00', 'to' => '17:00'],
        'effect' => Effect::Allow,
        'priority' => 20,
        'enabled' => true,
    ],
]);
```

### Seasonal Availability

```php
// Summer season (June-August)
$facility->availabilityRules()->create([
    'type' => 'months_of_year',
    'config' => ['months' => [6, 7, 8]],
    'effect' => Effect::Allow,
    'priority' => 10,
    'enabled' => true,
]);

// Or using date ranges
$facility->availabilityRules()->create([
    'type' => 'date_range',
    'config' => [
        'from' => '06-01',
        'to' => '08-31',
        'kind' => 'yearly',
    ],
    'effect' => Effect::Allow,
    'priority' => 10,
    'enabled' => true,
]);
```

### 24/7 with Maintenance Windows

```php
// Default: always available
$service->availability_default = Effect::Allow;
$service->save();

// Weekly maintenance window (Sunday 2-4 AM)
$service->availabilityRules()->createMany([
    [
        'type' => 'weekdays',
        'config' => ['days' => [7]], // Sunday
        'effect' => Effect::Deny,
        'priority' => 10,
        'enabled' => true,
    ],
    [
        'type' => 'time_of_day',
        'config' => ['from' => '02:00', 'to' => '04:00'],
        'effect' => Effect::Deny,
        'priority' => 20,
        'enabled' => true,
    ],
]);
```

## Working with Rules

### Listing Rules

```php
$resource = Resource::find(1);

// Get all rules
$rules = $resource->availabilityRules;

// Get only enabled rules
$enabledRules = $resource->availabilityRules()
    ->where('enabled', true)
    ->orderBy('priority')
    ->get();

// Get rules by type
$weekdayRules = $resource->availabilityRules()
    ->where('type', 'weekdays')
    ->get();
```

### Updating Rules

```php
$rule = $resource->availabilityRules()->find($ruleId);

// Disable a rule temporarily
$rule->update(['enabled' => false]);

// Change priority
$rule->update(['priority' => 50]);

// Update configuration
$rule->update([
    'config' => ['days' => [1, 2, 3]], // Mon-Wed only
]);
```

### Deleting Rules

```php
// Delete a specific rule
$resource->availabilityRules()->find($ruleId)->delete();

// Delete all rules of a type
$resource->availabilityRules()
    ->where('type', 'blackout_date')
    ->delete();

// Clear all rules
$resource->availabilityRules()->delete();
```

## Checking Availability

### Basic Checks

```php
use RomegaSoftware\Availability\Support\AvailabilityEngine;

$engine = app(AvailabilityEngine::class);

// Check current availability
$isAvailable = $engine->isAvailable($resource, now());

// Check future availability
$tomorrow = now()->addDay();
$isAvailableTomorrow = $engine->isAvailable($resource, $tomorrow);

// Check specific datetime
$checkTime = Carbon::parse('2025-06-15 14:30:00');
$isAvailable = $engine->isAvailable($resource, $checkTime);
```

### Batch Checking

```php
// Check multiple times
$times = [
    now(),
    now()->addHour(),
    now()->addDay(),
    now()->addWeek(),
];

$availability = [];
foreach ($times as $time) {
    $availability[$time->toDateTimeString()] = $engine->isAvailable($resource, $time);
}
```

### Finding Next Available Slot

```php
function findNextAvailable($resource, $startTime, $maxDays = 30) {
    $engine = app(AvailabilityEngine::class);
    $current = $startTime->copy();
    $end = $startTime->copy()->addDays($maxDays);
    
    while ($current <= $end) {
        if ($engine->isAvailable($resource, $current)) {
            return $current;
        }
        $current->addHour();
    }
    
    return null;
}

$nextSlot = findNextAvailable($resource, now());
```

## Timezone Handling

### Setting Timezones

```php
// On the model
$resource->availability_timezone = 'America/New_York';
$resource->save();

// Rules are evaluated in the resource's timezone
$resource->availabilityRules()->create([
    'type' => 'time_of_day',
    'config' => ['from' => '09:00', 'to' => '17:00'], // 9 AM-5 PM EST
    'effect' => Effect::Allow,
    'priority' => 10,
    'enabled' => true,
]);
```

### Checking Across Timezones

```php
// User in London checking NY resource availability
$userTime = Carbon::parse('2025-01-15 14:00:00', 'Europe/London');
$isAvailable = $engine->isAvailable($resource, $userTime);
// The engine automatically converts to resource's timezone for evaluation
```

## Default Behavior

### Allow by Default

```php
$resource->availability_default = Effect::Allow;
// Resource is available unless rules say otherwise
```

### Deny by Default

```php
$resource->availability_default = Effect::Deny;
// Resource is unavailable unless rules explicitly allow
```

## Best Practices

### 1. Use Clear Priority Levels

```php
// Good: Clear priority groups
const PRIORITY_BASE = 10;      // Base availability
const PRIORITY_SCHEDULE = 20;  // Regular schedule
const PRIORITY_OVERRIDE = 30;  // Special overrides
const PRIORITY_BLACKOUT = 40;  // Blackout dates (highest)
```

### 2. Name Your Rules

```php
// Store a description in config
$resource->availabilityRules()->create([
    'type' => 'weekdays',
    'config' => [
        'days' => [1, 2, 3, 4, 5],
        '_description' => 'Regular weekday schedule',
    ],
    'effect' => Effect::Allow,
    'priority' => 10,
    'enabled' => true,
]);
```

### 3. Group Related Rules

```php
// Create a service method
public function setBusinessHours($from, $to, $days = [1,2,3,4,5])
{
    $this->availabilityRules()->createMany([
        [
            'type' => 'weekdays',
            'config' => ['days' => $days],
            'effect' => Effect::Allow,
            'priority' => 10,
            'enabled' => true,
        ],
        [
            'type' => 'time_of_day',
            'config' => ['from' => $from, 'to' => $to],
            'effect' => Effect::Allow,
            'priority' => 20,
            'enabled' => true,
        ],
    ]);
}
```

## Next Steps

- [Rule Types](Rule-Types) - Detailed guide to each rule type
- [Priority System](Priority-System) - Understanding evaluation order
- [Complex Scenarios](Complex-Scenarios) - Advanced implementation patterns